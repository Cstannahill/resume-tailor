# Resume ingest merge

`POST /resumes/ingest` builds a seed from the raw text, asks the model for the same fields, and stores `mergeInsights(seed, model)`. The route returns 201 `{ data: { record, insight } }`. `insight` is that merged object. The Prisma columns are `extractedSummary`, `skills`, `experience`, `education`, and `contact`.

Sources: `src/modules/resumes/resume.service.ts` (`seedInsightFromText`, `mergeInsights`, `extractResumeInsights`), `src/prompts/basePrompts.ts` (`createResumeExtractionPrompt`).

The prompt also asks for `confidenceNotes`. `mergeInsights` does not read that key.

## Seed

The seed always runs. It is what remains for any field the model leaves empty.

### Summary

The first three physical lines (`split('\n')`) are joined with a single space, then cut at 280 characters. There is no ellipsis. A blank line inside that window becomes an extra space. The cut can end mid-word, and lines after the third are left out.

```text
Ada Lovelace
ada@analytical.engine
London
```

stores `Ada Lovelace ada@analytical.engine London`.

### Skills

A line is scanned when `/skills?/i` matches anywhere on it. The line is split on comma, `•`, `|`, or `-`, each piece is trimmed, and a piece is kept when its length is greater than 1. A line with no delimiter is one piece, so the heading `Skills` is stored as a skill and `Technical Skills` is stored as one skill. `I am skilled in cooking` matches because `skilled` contains `skill`, and the whole line is the piece.

Pieces are deduped with a case-sensitive `Set` in first-seen order, then capped at 25. `TypeScript` and `typescript` are both kept. A hyphen inside a token splits it, which is why `full-stack` becomes `full` and `stack`.

### Experience

Paragraphs are separated by a blank line (`split(/\n{2,}/)`). A paragraph is kept when `/(engineer|developer|manager|lead)/i` matches anywhere, with no word boundary. `leadership`, `leading`, and `mislead` match `lead`. `Management` does not match `manager`. `Engineering` matches `engineer`.

The first four matching paragraphs, in document order, are kept. A fifth is dropped. Nothing sorts by date.

Single newlines inside a paragraph stay one job:

| Line in the paragraph | Stored field |
| --- | --- |
| 1 | `company` |
| 2 | `role`. A one-line paragraph leaves `role` undefined, and JSON storage omits the key |
| 3 onward | `achievements`, at most three lines |

An achievement line drops one leading `•`, `*`, or `-` only when that character is the first character of the line. `  - Built` stays `- Built` after trim. `1. Built` and an en-dash stay as written. Empty lines are dropped.

```text
Engineering leader with a decade of platform work.
I enjoy leadership and mentoring.

Software Engineer, Acme
2019-2024
- Built the billing API
* Cut latency
• Mentored three engineers
1. This fourth line is dropped
```

The first paragraph is stored with company `Engineering leader with a decade of platform work.`, role `I enjoy leadership and mentoring.`, and `achievements: []`. The second is company `Software Engineer, Acme`, role `2019-2024`, and the three bullets. The numbered line is past the three-line cap.

### Education and contact

The seed education list is always `[]`.

Contact keeps the first email match and the first phone match. Later addresses and numbers are ignored. The email keeps the casing from the resume text. A date that the phone pattern also accepts can land in `role` and in `contact.phone` from the same line.

## Merge

Unparseable model text becomes `{}`, and every field stays on the seed. A parsed object is not checked against the prompt schema.

| Model value | Stored value |
| --- | --- |
| `summary` missing or null | Seed summary |
| `summary: ""` | `""`. `??` leaves an empty string in place |
| `skills: []`, missing, or null | Seed skills |
| `skills` non-empty array | That array. Seed skills are not unioned in. The length filter and the cap of 25 are not applied again |
| `experiences: []`, missing, or null | Seed paragraphs |
| `experiences` non-empty array | That array, in place of every seed paragraph. The four-paragraph cap is not applied again. Extra keys on each object stay. Ingest does not use the section PATCH normalizer |
| `education: []`, missing, or null | `[]` |
| `education` non-empty array | That array |
| `contact` missing or null | Seed contact |
| `contact` object | Shallow merge. Keys from the model override. Seed keys the model omitted stay |

A non-empty string in `experiences` or `education` counts as present because the check is `.length`. Those columns are JSON, so the string is stored. Later experience lines keep only array elements that are objects, so a string in `experience` produces no highlight lines.

A non-empty string in `skills` also counts as present. `skills` is `String[]`. Prisma rejects that create, the response is 500 `Internal Server Error` (the error is not an `HttpError`), and no resume row or ingest insight is written. The model call has already finished. A non-string element inside a skills array fails the same way.

A string `contact` is spread as character keys `"0"`, `"1"`, and so on, beside the seed email and phone. The seed email stays.

## Where the merged row is read

`syncResumeTechnologies` links each final skill name. Two `resume-ingest` insights are then inserted: one payload is `{ resumeText, seed }`, the next is the merged object.

- Tailor reads `extractedSummary` and `skills`. An empty summary is omitted.
- Section prompts and the developer report read `extractedSummary`, `skills`, and up to three experience objects. They do not read `education` or `contact`.

The studio ingest form drops `{ record, insight }` and reloads `GET /resumes`. That payload has no `insight`, and the builder reads `resume.insight`, so the editor opens on its built-in template. The columns above are still what later prompts receive. A seed skill such as `Skills: TypeScript` is a different token from the job matcher's `TypeScript`. See `job-technology-names.md`.
