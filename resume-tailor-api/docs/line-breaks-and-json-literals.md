# Line breaks and JSON literals

`seedInsightFromText` and `parseJsonResponse` both decide where a block ends before any schema check. A Windows resume and a model payload of `null` or `false` do not follow the Unix-blank-line and "any JSON object" stories.

Sources: `src/modules/resumes/resume.service.ts` (`seedInsightFromText`, `mergeInsights`), `src/utils/json.ts`, `src/modules/intelligence/jobIntelligence.service.ts`, `src/modules/profile/profile.service.ts`, `src/modules/retrieval/retrieval.service.ts`.

## Resume text splits on `\n` only

Experience blocks split on `/\n{2,}/`: two or more `\n` characters in a row. These are still one block:

| Bytes between jobs | Splits? |
| --- | --- |
| `\n\n` | Yes |
| `\r\n\r\n` (CRLF blank line) | No. The `\n`s are separated by `\r`. |
| `\n \n` or `\n\t\n` | No. A space or tab sits between the newlines. |
| `\r` only | No `\n` at all, so the file is one line. |

The studio upload path reads `.txt` with `file.text()`, which keeps CRLF. Those bytes are part of the 200-character client minimum and of `resumeText`.

Summary is `split('\n').slice(0, 3).join(' ')` with no per-line trim, then cut at 280. A CRLF line keeps its `\r`, and that character counts toward 280. A CRLF blank line inside the first three lines is the line `"\r"`, so the summary contains carriage returns (`"Jane Doe\r \r Engineer"`). A Unix blank line in that window is an empty string and becomes a space.

Skill lines, company, role, and achievement lines are trimmed, so a trailing `\r` is removed there. The summary is the column that keeps it. Later tailor and section prompts read `extractedSummary`.

### One CRLF resume becomes one experience

For this text with `\r\n` line endings:

```text
Jane Doe
Engineer
Seattle

Acme
Developer
- Built the API
```

`split(/\n{2,}/)` returns one chunk. The keyword test matches `Engineer`, so the chunk is kept. After trim:

| Field | Value |
| --- | --- |
| `company` | `Jane Doe` |
| `role` | `Engineer` |
| `achievements` | `Seattle`, `Acme`, `Developer` |

The blank line and `- Built the API` are dropped by the three-achievement cap. The same text with `\n\n` between the jobs is two experiences, and `Built the API` is the second job's achievement. A space on the blank line collapses the same way as CRLF.

Summary for the CRLF sample is `Jane Doe\r Engineer\r Seattle\r`.

## What `parseJsonResponse` accepts

Candidates stay in this order: the trimmed payload, the first fence capture, the first `{` through the last `}`, then the first `[` through the last `]`. The first `JSON.parse` result that is not `undefined` is returned. `null` is a successful parse.

The fence regex is a case-insensitive match of three backticks, an optional `json` tag, a non-greedy body, and a closing fence (`CODE_FENCE_PATTERN` in `src/utils/json.ts`).

| Opening fence | Capture |
| --- | --- |
| Tag `json` or `JSON` | The body. `json` is the only language tag the group consumes. |
| No tag | The body. |
| Tag `javascript` (or any other word) | Starts at that word. The candidate usually fails `JSON.parse`. |
| Unclosed fence | No fence candidate. A later `{...}` slice can still succeed. |

Only the first fence is read (`String.match`, not every fence). A second fence is reached only when the greedy brace or bracket slice happens to be valid JSON.

A payload whose first fence body is `see {this}` and whose second fence body is `{"content":"Hi"}` returns `undefined`. The first capture is `see {this}`. The brace slice runs from the `{` in `{this}` through the last `}` and is not valid JSON. A `javascript` fence around `null` is also `undefined` (the capture is `javascript\nnull`, and there are no braces). A `json` fence around `null` returns `null`.

A `javascript` fence around `{"content":"Hello"}` still returns that object, because the fence candidate fails and the brace slice succeeds.

Whitespace-only text returns `undefined` before any candidate. The JSON text `""` (two quote characters) parses as an empty string and is not `undefined`.

## Callers treat `null` differently from `false`

`??` replaces only `null` and `undefined`. `if (parsed)` also rejects `false`, `0`, and `""`.

| Parsed value | Job intel | Resume merge | Developer report | Tailor |
| --- | --- | --- | --- | --- |
| `undefined` (unparseable, or blank) | Fallback object, **200** | `{}`, seed kept | Throws, **500** | Raw text stored. HTTP recommendations use the unstructured note. |
| `null` | Same fallback (`null ?? fallback`), **200** | Same seed path | Throws (`!parsed`) | Same as unparseable. `null` is falsy, so the parsed branch does not run. |
| `false`, `0`, or `""` | **500**. `??` keeps the literal, and `.requiredTechnologies.map` throws. | Seed kept. Those values have no `summary` / `skills` fields, so property reads do not throw. | Throws | Same as unparseable (`if (parsed)` is false). |
| Non-empty string or array | **500** (no `requiredTechnologies` array) | Seed kept | **200**. The string or array is the response body. | Truthy, so the parsed branch runs. HTTP `recommendations` is that string or array. |

`{}` is still the documented object-missing-keys path: job intel 500s, and the developer report returns 200.

The model call has already finished when job intel throws. The client sees `Internal Server Error`, not the parse literal.
