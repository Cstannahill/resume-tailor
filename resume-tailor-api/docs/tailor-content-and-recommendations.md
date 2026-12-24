# Tailor content and recommendations

`POST /retrieval/tailor` writes one `TailoredAsset` row and returns `{ record, recommendations }`. The string stored in `TailoredAsset.content` and the object stored in `recommendations` are chosen separately from the HTTP `recommendations` value.

Sources: `src/modules/retrieval/retrieval.service.ts` (`tailorJobMaterials`), `src/repositories/assets/tailoredAsset.repository.ts`, `src/utils/json.ts`, `prisma/schema.prisma` (`TailoredAsset.content` is `String`). How the studio reads the 201 body: `resume-tailor-frontend/docs/cover-letter-form-and-silent-validation.md`.

Auth is required. `userId` comes from the JWT. The route returns **201** when the insert succeeds.

## What lands in `content`

```ts
const content = parsed?.content ?? response.content;
```

`parsed` is the `parseJsonResponse` result. `??` replaces only `null` and `undefined`.

| Parsed model output | Value written to `content` |
| --- | --- |
| Unparseable text, `null`, `false`, `0`, `""`, a non-empty string, or an array | The raw model string (`response.content`). `.content` on those values is missing, so the fallback runs. |
| Object with `content` missing or `null` | The raw model string, including the JSON the model just returned. |
| Object with `content: ""` | `""`. The empty string is stored. |
| Object with a string `content` | That string. |
| Object whose `content` is a number, boolean, array, or object | That value is passed to Prisma. `content` is a `String` column, so the insert throws. The client sees **500** `Internal Server Error`. No row is written. The model call has already finished. |

A successful parse is not a schema check. Extra keys stay on the parsed object and do not change this table.

`GET /retrieval/tailored` later returns the stored `content` string. There is no rewrite step after insert.

## Database recommendations versus the HTTP body

When `parsed` is truthy, the insert copies three fields:

```ts
recommendations: {
  projectHighlights: parsed.projectHighlights,
  resumeBullets: parsed.resumeBullets,
  alignmentNotes: parsed.alignmentNotes
}
```

A missing key is copied as `undefined`. The row does **not** keep `content` or any other parsed key.

The HTTP body is different:

```ts
recommendations: parsed ?? {
  projectHighlights: [],
  resumeBullets: [],
  alignmentNotes: "LLM returned unstructured response."
}
```

| Parse result | HTTP `recommendations` | Row `recommendations` |
| --- | --- | --- |
| Falsy (`undefined`, `null`, `false`, `0`, `""`) | The unstructured fallback object | Column omitted (`null`) |
| Truthy object | That object, including `content` and extra keys | The three fields above |
| Truthy string or array | That string or array | The three fields, each `undefined`, because a string or array has none of those properties |

`TailoredJobMaterial` types the HTTP field as the three-key object. The handler returns whatever `parsed` is.

## Resume and project ids on the row

`resumeId` on the row is `resume?.id ?? null` after lookup. A body `resumeId` that does not match a row stores `null`, and the prompt used `No resume available.`

`projectIds` on the row are the ids that `getProjectById` found, in request order. Unknown ids are dropped. An empty `projectIds` array, or an omitted key, loads the three newest projects in the database.

## Related codepaths

- `src/modules/retrieval/retrieval.service.ts`
- `src/modules/retrieval/retrieval.controller.ts`
- `src/repositories/assets/tailoredAsset.repository.ts`
- `src/routes/retrieval.routes.ts`
- `prisma/schema.prisma` (`TailoredAsset`)
