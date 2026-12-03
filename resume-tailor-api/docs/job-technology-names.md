# Job technology names

`POST /intelligence/job` returns 200 with the parsed object on `insights` and a separate `matches` block. Matching uses truthy `name` strings only. `importance` is not a filter.

Sources: `src/modules/intelligence/jobIntelligence.service.ts`, `src/prompts/basePrompts.ts` (`createJobDescriptionInsightsPrompt`). How the studio draws the raw array: `resume-tailor-frontend/docs/job-technology-rows.md`.

When `requiredTechnologies` is missing, null, or not an array, reading `.map` throws and the route is 500. The cases below are arrays. The route returns 200.

## Names that enter the set

```javascript
Array.from(new Set(
  insights.requiredTechnologies.map((tech) => tech.name).filter(Boolean)
))
```

| Element | Name kept |
| --- | --- |
| `"TypeScript"` | None. A string has no `name` |
| `{ "importance": "core" }` | None |
| `{ "name": "" }` | None |
| `{ "name": " Go " }` | `" Go "`, spaces included |
| `{ "name": "Go" }` twice | `"Go"` once |

The `Set` is case-sensitive and does not trim. `"Go"`, `"go"`, and `" Go "` are three requirements. An array of plain strings produces an empty name list.

## Empty list and exact list

`Project.technologies` holds language labels from indexing (`TypeScript`, `Go`). It does not hold library names from a job description.

An empty name list skips `hasSome`. The query loads the 25 newest projects by `updatedAt`, with no owner filter. `buildProjectMatches` then drops every row: a project is kept only when one of its technologies is in the required set, and that set is empty. The caller's resumes go through the same name set, so they drop too. `matches.projects`, `matches.resumes`, `coverage.covered`, and `coverage.missing` are empty arrays. `insights` is still the parsed object, original array included.

A non-empty name list uses `hasSome` with those exact strings. `" Go "` does not load a project tagged `Go`. `"go"` does not either. The following compare trims and lowercases, and it only sees projects `hasSome` already returned. A project tagged `Go` is loaded when the name list contains `Go`. After that, both `Go` and `go` count as covered when both names were requested. `coverage.covered` can list both casings. `coverage.missing` uses the same trimmed lowercase check against the original name strings.

Resume overlap compares each `Resume.skills` entry, trimmed and lowercased, to that name list. A skill stored as `Skills: TypeScript` (the ingest seed in `resume-ingest-merge.md`) does not equal `typescript`.
