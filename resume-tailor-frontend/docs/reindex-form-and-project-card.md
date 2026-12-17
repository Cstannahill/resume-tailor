# Reindex form and the project card

The index form is what turns a blank description into a cleared database column, and the project card is where that shows up. The API write rules are in `resume-tailor-api/docs/reindex-and-file-window.md`.

Sources: `src/components/modules/projects/project-indexer.tsx`, `src/components/modules/projects/project-list.tsx`, `src/app/page.tsx`, `src/services/projects.ts`.

## A blank description is omitted

`emptyToUndefined` trims a string and returns `undefined` when the trim is empty. The description field uses that preprocess. `apiRequest` sends the payload with `JSON.stringify`, which drops keys whose value is `undefined`.

The API then stores `description ?? null`, so a second index with the box left blank sets `Project.description` to SQL `NULL` and clears the previous blurb. Whitespace-only text takes the same path.

The form does not send JSON `null`. A client that does gets HTTP 400, because the route schema is `z.string().optional()`. A client that sends `description: ""` stores an empty string. `"" ?? null` stays `""`.

The name field is `z.string().min(2)` and is always sent. That string becomes `Project.name` on the matched row. Indexing the same repository URL again under another name renames the row. The id does not change.

The repository URL and the local path are sent as trimmed text. The API matches that exact string. Pasting `https://github.com/org/repo.git` after a previous index of `https://github.com/org/repo` creates a second project. The placeholder `C:\projects\sample` is sent unchanged; the API stats that path on the machine that runs the API.

GitHub submits `shallow: true`. Tags are still split on commas and included for the GitHub source. The API accepts `tags` and does not store them.

## The card waits for a manual refetch

`app/page.tsx` renders `<ProjectIndexer />` with no `onIndexed` callback. The index mutation does not invalidate the `["projects"]` query. `ProjectList` updates when its refresh button calls `refetch`.

After that refetch, the card shows:

| UI | Source |
| --- | --- |
| Heading | `project.name` |
| Paragraph under the heading | `project.description`. `NULL` renders as an empty paragraph. |
| Badge | `project.technologies[0]`, or the word `LLM` when that element is missing |
| Two bullets | `project.highlights.slice(0, 2)` |
| Footer | The first three `technologies`, joined with ` / `, and `formatDate(project.updatedAt)` |

`summary` is not rendered. The two bullets are the first two highlight strings, which are `Analyzed N key source files` and `Primary languages: ...`. The third highlight, `Detected N exported components`, is stored and hidden on this card.

The list query is `GET /projects` with no `mine` filter. A reindex that moves `ownerId` to someone else still appears here for every signed-in session. The detail route is the one that starts returning 403 for the previous owner.
