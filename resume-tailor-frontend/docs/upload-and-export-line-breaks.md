# Upload and export line breaks

The ingest file reader and the cover-letter exporter do not treat a blank line as "a line with nothing visible." They look for `\n` characters. The API rules for the stored resume are in `resume-tailor-api/docs/line-breaks-and-json-literals.md`.

Sources: `src/components/modules/resume/resume-ingest-form.tsx`, `src/components/modules/retrieval/cover-letter-workbench.tsx` (`parseCoverLetterContent`, export `useMemo`), `src/lib/exporters.ts`.

## `.txt` uploads keep CRLF

The file input `accept` is `.txt,.pdf`. `handleFile` always uses `file.text()` and writes that string into `resumeText`.

A Windows `.txt` file still contains `\r\n`. Those `\r` bytes count toward the form minimum of 200 characters. The API then runs the seed in `seedInsightFromText`: experience blocks split only on consecutive `\n`, and the summary keeps the carriage returns. PDF bytes are still not parsed.

The suggestion card is a different path. `extractLines` in the resume builder deletes `\r` before it splits lines. Ingest does not.

## Cover-letter export

`result` is split with `/\n{2,}/`. Each piece then replaces `\n` with a space and trims. `\r` is not removed.

| `result` | Exported lines |
| --- | --- |
| `Hello\n\nWorld` | `Hello`, `World` |
| `Hello\r\n\r\nWorld` | one line, `Hello\r \r World` |
| `Hello\n \nWorld` | one line, `Hello World` (the space-only line is not a separator; trim drops the edges) |

`exportToPdf` and `exportToDocx` write those strings as-is. The buttons still have no `catch`.

`setResult` stores the parsed letter before the textarea shows it. Export reads that state. A later keystroke replaces it with the textarea value.

## Fences left on `record.content`

`parseCoverLetterContent` is not `parseJsonResponse`. It strips fences only when the string starts with three backticks. The stripper deletes every `json` tag (any case) and every remaining fence marker, then trims (`stripCodeFences`).

| Stored `content` | Letter the studio keeps |
| --- | --- |
| `Hello` (server already took `parsed.content`) | `Hello`. The stripper does not run. |
| A `json` fence whose body is `{"content":"Hello"}` | `Hello`, after the client parses the stripped body. |
| A `javascript` fence whose body is `not json` | The word `javascript` plus the body. That word is not removed, `JSON.parse` fails, and the cleaned string is the letter. |
| Prose, then a fence | No strip. The string does not start with a fence. |

The server parser can still turn a `javascript` fence around a JSON object into `content: "Hello"` via its brace slice, so the client never sees that fence. The client path above is the one where the server stored the raw text.
