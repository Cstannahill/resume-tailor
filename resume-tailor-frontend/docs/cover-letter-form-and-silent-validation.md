# Cover letter form, parse, and silent validation

The cover-letter studio posts `POST /retrieval/tailor`, then decides what text to show from `record.content`. Three workspace forms also reject input with no field message. The API write rules are in `resume-tailor-api/docs/tailor-content-and-recommendations.md`.

Sources: `src/components/modules/retrieval/cover-letter-workbench.tsx`, `src/components/modules/resume/resume-ingest-form.tsx`, `src/components/modules/projects/project-indexer.tsx`, `src/components/modules/auth/auth-panel.tsx`.

## Client floors on the tailor form

The Generate button calls `form.handleSubmit`. The Zod schema is:

| Field | Client rule | API rule |
| --- | --- | --- |
| `jobTitle` | `min(2)` | `min(1)` |
| `jobDescription` | `min(100)` with message `Paste the job description for the AI to reason.` | `min(30)` |
| `resumeId` | optional string | optional string |
| `projectIds` | optional string array | optional string array |

The form does not render `formState.errors`. A title of one character, or a description under 100 characters, leaves the button idle. No toast runs, because the mutation never starts.

`resumeId: ""` from **Auto-select latest** still passes this schema and is posted. Whitespace counts toward both minima. The form does not trim.

The same silent pattern is on the other two Zod forms:

| Form | Client rule that can fail with no message |
| --- | --- |
| Resume ingest | `resumeText` `min(200)` (`Provide at least a few paragraphs of text.`) |
| Project index | `name` `min(2)`, GitHub URL, local path `min(2)`, plus the GitHub/local required checks |

The auth panel is the form that prints those messages under the inputs.

## What the textarea shows after a 201

`onSuccess` calls `parseCoverLetterContent(payload.record.content, payload.recommendations)` and stores the returned `content` in the textarea.

`record.content` is always a string when the insert succeeded. The parser:

1. Returns `""` when `raw` is missing or `""`.
2. If `raw` is an object, uses `raw.content` when present. The API stores a string, so this branch is for a caller that passed an object.
3. Trims the string. Strips fences only when the trimmed text starts with three backticks.
4. `JSON.parse`s the cleaned text. Uses `parsed.content` only when that value is a string. Otherwise the textarea gets the cleaned text itself.
5. If `JSON.parse` throws, the textarea gets the cleaned text.

So when the API stored the raw JSON because the model object had no string `content`, the textarea shows that JSON unless `content` inside it is a string. Recommendation chips still read `projectHighlights`, `resumeBullets`, and `alignmentNotes` from the parse, then from the HTTP `recommendations` object.

HTTP `recommendations` is the parsed model value. When that value is a string or array, `payload.recommendations.projectHighlights` is `undefined`, and the chips fall back to empty arrays. The letter text is still `record.content`, which in that case is the raw model string.

Export stays disabled while `result` is empty. An API row whose `content` is `""` therefore leaves PDF and DOCX disabled.

## Related codepaths

- `src/components/modules/retrieval/cover-letter-workbench.tsx` (`parseCoverLetterContent`, form schema)
- `src/components/modules/resume/resume-ingest-form.tsx`
- `src/components/modules/projects/project-indexer.tsx`
- `src/services/retrieval.ts`
- `resume-tailor-api/src/modules/retrieval/retrieval.service.ts`
