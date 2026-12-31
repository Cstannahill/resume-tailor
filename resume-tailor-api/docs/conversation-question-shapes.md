# Conversation question shapes

Persona coaching stores the active prompt as `ConversationSession.currentQuestion`, a nullable string. The HTTP body still returns the model's `question` / `nextQuestion` value as parsed. Those two copies can disagree, and a later respond then treats the session as finished.

This is distinct from the start-path note that a `question` object with no `text` stores `currentQuestion` null, from the missing-`evaluation` Prisma 500, and from the studio history row that reads `response.question.text` on a string column.

Sources: `src/modules/conversations/conversation.service.ts` (`generatePersonaQuestion`, `evaluateAnswer`, `startConversation`, `submitConversationAnswer`), `src/repositories/conversations/conversation.repository.ts`, `src/repositories/insights/insight.repository.ts`, `src/repositories/technologies/technology.repository.ts` (`ensureTechnologies`), `src/routes/conversation.routes.ts`, `prisma/schema.prisma` (`ConversationSession.currentQuestion`, `ConversationResponse.evaluation`, `ConversationResponse.followUpPlan`, `Insight.level`). Studio rendering of the same payloads: `resume-tailor-frontend/docs/coach-next-question-shapes.md`.

Auth is required. `userId` comes from the JWT. Start returns **201**. Respond returns **200** when every write succeeds.

## Start: what `parsed.question` becomes

```ts
const parsed = parseJsonResponse<{ question: ConversationQuestion }>(response.content);
return parsed?.question ?? { text: 'Describe how you would architect...', difficulty: 'medium' };
```

The canned object is used only when `parsed` is missing or `parsed.question` is `null` or `undefined`. `??` keeps `""`, `0`, and `false`. A successful parse is not a schema check.

`startConversation` then writes `currentQuestion: question.text`. `createConversationSession` stores `input.currentQuestion ?? null`, so `undefined` becomes SQL `NULL`.

| Parsed `question` | HTTP `initialQuestion` | Stored `currentQuestion` | Next respond |
| --- | --- | --- | --- |
| Missing / null | Canned object | Canned `text` | Session stays open |
| Object with string `text` | That object | That string | Session stays open if the string is non-empty |
| Object with `text: ""` | That object | `""` (`??` keeps the empty string) | `!session.currentQuestion` is true, so the handler throws `Conversation session not found or already completed` |
| Object with no `text`, or `text` null | That object | `NULL` | Same already-completed throw |
| `""`, `0`, `false`, a non-empty string, an array, or another non-object | That value | `NULL`, because `.text` is missing | Already-completed throw |
| Object whose `text` is a number, boolean, array, or object | That object | That value is passed to Prisma. `currentQuestion` is `String?`, so create throws. **500**. No session row. The model call has already finished. |

The already-completed throw is a generic `Error`, so the client sees **500** `Internal Server Error`.

Whitespace-only `text` such as `" "` is stored and is truthy, so the session stays open.

## Respond: what `nextQuestion` writes

```ts
currentQuestion: evaluation.nextQuestion?.text ?? null
```

`evaluateAnswer` returns the parsed object as-is when `parseJsonResponse` succeeds. Optional chaining reads `.text` only when `nextQuestion` is non-nullish.

| Parsed `nextQuestion` | Stored `currentQuestion` | HTTP `evaluation.nextQuestion` |
| --- | --- | --- |
| Missing or `null` | `NULL` (session complete) | omitted / `null` |
| Object with string `text` | That string | That object |
| Object with `text: ""` | `""` | That object. The next respond treats `""` as complete. |
| Object with no `text` | `NULL` | That object |
| `""`, `0`, `false`, a non-empty string, an array, or another non-object | `NULL`, because `.text` is missing | That same value |

A string `nextQuestion` therefore completes the session on the server even though the HTTP body still contains that string.

`submitConversationAnswer` returns the session from `appendConversationResponse` **before** this `currentQuestion` write. The respond `data.session.currentQuestion` is still the question that was just answered. `GET /conversations/session/:id` is the stored next value.

## Evaluation fields that must be strings

`appendConversationResponse` writes `evaluation` and `followUpPlan` before either insight insert.

| Field | Column | Missing / null | Non-string value |
| --- | --- | --- | --- |
| `evaluation` | required `String` | Prisma insert throws, **500**, no response row | Same **500**. Already noted for a missing `evaluation` key. |
| `followUpPlan` | `String?` | Stored as `null` (`??`) | Prisma insert throws, **500**, no response row |
| `proficiencyLevel` | `Insight.level` required `String` | Evaluator insight create throws after the response row exists | Same throw if the value is not a string Prisma accepts |

A throw on the evaluator insight leaves `currentQuestion` on the question that was just answered. Retrying the same answer inserts another `ConversationResponse`.

`userAnswer` must be a non-empty string (`min(1)`). Whitespace-only answers pass. There is no trim.

## `evaluation.insights` as technology names

After the first answer, session `insights` are replaced with `{ lastEvaluation }`, so `extractFocusAreasFromInsights` returns `[]`. The evaluator insight then uses:

```ts
const technologyNames = focusAreas.length > 0 ? focusAreas : evaluation.insights;
```

`createInsight` attaches technologies only when `technologyNames?.length` is truthy.

| `evaluation.insights` | What happens |
| --- | --- |
| Missing, `null`, `[]`, or another value with no `length` | No technology links |
| Array of strings | `ensureTechnologies` trims, drops empty names, and links the rest |
| Array that contains a non-string | `name.trim()` throws. Response row already exists. **500**. |
| Non-empty string | `.length` is the character count, so attach runs. Strings have no `.map`, so `ensureTechnologies` throws. Response row already exists. **500**. |

The first answer still prefers start-of-session `focusAreas` when that array is non-empty, even if `evaluation.insights` is a string.

## Related codepaths

- `src/modules/conversations/conversation.service.ts`
- `src/modules/conversations/conversation.controller.ts`
- `src/repositories/conversations/conversation.repository.ts`
- `src/repositories/insights/insight.repository.ts`
- `src/repositories/technologies/technology.repository.ts`
- `src/routes/conversation.routes.ts`
- `prisma/schema.prisma`
