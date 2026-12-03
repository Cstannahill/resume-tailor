# Job technology rows

The job intelligence card renders `result.insights.requiredTechnologies`. It does not render the name list the matcher kept.

Sources: `src/components/modules/intelligence/job-intel-workbench.tsx`, `src/app/cover-letter/page.tsx`, `src/components/modules/retrieval/cover-letter-workbench.tsx`. Name filtering and `hasSome`: `resume-tailor-api/docs/job-technology-names.md`.

| Array contents | Card |
| --- | --- |
| Missing or `[]` | `No technologies detected.` |
| `"TypeScript"`, or `{ importance: "core" }` with no name | A row whose name is blank. The empty-state sentence stays hidden because `length > 0`. `key` is `tech.name`, so rows with no name share one key |
| `{ name: " Go ", importance: "core" }` | The name, spaces included, and the importance text |

Any 200 toasts `Job insights ready`, including a result whose match lists are empty. Empty covered and missing lists render `None`.

The cover-letter page copies `matches.resumes[0].id` and every project id on `matches.projects`. The tailor form writes those values only when the resume id is present and the project id list has a length. An analysis that kept no names therefore:

- copies the analyzer's job title and job description onto the tailor form
- leaves the resume select and the project chips as they were
- shows the banner `selected 0 projects and 0 resumes`

A later analysis that does return project ids appends them to the chips already selected. It does not replace that selection. The banner counts the new payload, which can be `0` while older chips stay highlighted.
