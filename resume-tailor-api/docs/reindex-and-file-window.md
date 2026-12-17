# Reindex writes and the file window

`POST /projects/index` updates an existing row in place when the source string matches, and the files it analyzes are the first 250 paths a concurrent walk emits. The row id stays. `createdAt` stays. `updatedAt` moves, so `GET /projects` (ordered by `updatedAt` desc) returns that row first on the next read.

Sources: `src/modules/projects/projectIndexing.service.ts`, `src/modules/projects/projectIndexing.controller.ts`, `src/repositories/projects/project.repository.ts`, `src/prompts/basePrompts.ts` (`createProjectSummaryPrompt`). Walk behavior is fast-glob 3.3.2 and `@nodelib/fs.walk` 1.2.8, the versions pinned in `package.json`.

## The match key is the exact source string

The HTTP handler sets `userId` from the authenticated user, then `indexProject` stores:

| Source kind | `repoUrl` written | `localPath` written | Lookup |
| --- | --- | --- | --- |
| `github` | the body `repoUrl` | `null` | `findFirst` where `repoUrl` equals that string |
| `local` | `null` | the body `path` | `findFirst` where `localPath` equals that string |

`null` is omitted from the `OR`, so a GitHub index does not also match on `localPath`. Comparison is the PostgreSQL text match: case-sensitive, no trimming, no `.git` stripping.

`https://github.com/org/repo` and `https://github.com/org/repo.git` are two rows. The same tree indexed once by URL and once by a local path is also two rows, because each write clears the other column. A later index still cannot see the cleared column, so the two rows never merge.

`findFirst` has no `orderBy`. When several rows already share that exact string, Prisma returns one of them and the update applies to that id.

## Every index replaces the same columns

`upsertProject` writes this set on both create and update:

| Column | Value on a GitHub reindex |
| --- | --- |
| `name` | The body `name`. A second index with a different name renames the row. |
| `description` | `request.description ?? null`. An omitted description becomes SQL `NULL` and clears the previous blurb. |
| `repoUrl` / `localPath` | The pair in the table above. The other locator is cleared. |
| `summary` | The raw model string from this run. |
| `keyFunctionality`, `technologies`, `highlights`, `filesAnalyzed` | Recomputed from this run's file window. |
| `keyMetrics` | `{ totalLinesOfCode, filesAnalyzed }` for that window. |
| `insights` | `{ files: fileInsights }` for that window. This JSON is replaced. |
| `ownerId` | The caller. The previous owner is replaced. |

`description: ""` stays `""`, because `??` only replaces `null` and `undefined`. The route schema is `z.string().optional()`, so a JSON `null` is HTTP 400 `Validation failed` and does not reach the write. The studio omits the key; see `resume-tailor-frontend/docs/reindex-form-and-project-card.md`.

`tags` is accepted by the route schema and never read. It does not change the row.

After the project update, artifacts are deleted and inserted for this window, technology links are resynced from the language list, and two `Insight` rows are inserted. Those insight rows accumulate. They are not how the project card gets its text. The card reads the project columns, which were replaced.

### Owner change

User A indexes `https://github.com/org/repo`. The row's `ownerId` is A. User B indexes that same URL. `findFirst` selects A's row, and the update sets `ownerId` to B.

`GET /projects/:id` returns 403 for A, because `ownerId` is set and is not A. `GET /projects` stays unscoped, so the dashboard list still includes the row for every caller. `GET /projects?mine=true` with A's token no longer includes it. Insight rows already stored for A remain; B's run appends two more.

## The 250 paths are arrival order

`analyzeSourceFiles` calls `fast-glob` 3.3.2 with `absolute: true`, `onlyFiles: true`, and the ignore globs in `projectIndexing.service.ts`. It does not pass `suppressErrors`, `concurrency`, or a sort.

Brace expansion is on by default, so the extension brace becomes one pattern per extension, plus `**/package.json`, `**/requirements.txt`, and `**/pyproject.toml`. `glob-parent` of each of those is `.`. fast-glob then merges every pattern whose base is `.` into a single walk (`convertPatternsToTasks` in fast-glob `out/managers/tasks.js`).

That walk uses `@nodelib/fs.walk` with `concurrency` equal to `os.cpus().length` (at least 1). Directory reads overlap. Names inside one directory stay in `readdir` order. Across directories, the order is whichever read finishes. fast-glob's async entry point flattens task results and does not sort. `unique` defaults to true, so a later duplicate path is dropped.

`entries.slice(0, 250)` keeps the first 250 paths that pass the filters. `package.json` and the other manifests share that walk. A manifest is analyzed when it is among those 250 emissions. It is not appended after the source files, and it has no reserved slot.

`filesAnalyzed`, `keyMetrics.filesAnalyzed`, and the highlight `Analyzed ${n} key source files` are this sliced length. Nothing records how many matches were dropped. The summary prompt then sends the first 15 objects of that same array (`createProjectSummaryPrompt`). `project.insights.files` and the `source_file` artifacts are the same slice. A reindex replaces all three with the new slice.

### When the walk fails

ENOENT during the walk is ignored (`ErrorFilter` treats only ENOENT as non-fatal, and `suppressErrors` stays false). Any other walk error rejects. `fs.readFile` of a selected file also rejects, for example when the file disappears between the walk and the read. The 250 reads run in one `Promise.all`.

Both failures happen before `upsertProject`, so no project row is written. The handler is a generic `Error`, and the client receives HTTP 500 `Internal Server Error`. For a GitHub index, `finally` still removes the clone directory.

### Line counts inside the window

Each file is read as UTF-8. `linesOfCode` is `content.split(/\r?\n/).length`.

| File bytes | `linesOfCode` |
| --- | --- |
| empty | 1 |
| `a\nb` | 2 |
| `a\r\nb` | 2 |
| `a\rb` | 1 (`\r` is not a break) |
| `a\n` | 2 (the trailing break adds an empty last element) |

A trailing `\r` on a CRLF line is removed by `\r?\n` before the count. Resume ingest splits on `\n` only and keeps that `\r` in the summary; this counter does not.
