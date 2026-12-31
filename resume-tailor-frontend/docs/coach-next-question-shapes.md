# Coach question shapes

`ConversationCoach` keeps the prompt in React state and renders `currentQuestion.text`. The API stores a string (or `null`) on the session and returns the model's `question` / `nextQuestion` value on the HTTP body. When that value is not an object with `text`, the card and the database disagree.

API write rules: `resume-tailor-api/docs/conversation-question-shapes.md`.

Sources: `src/components/modules/conversations/conversation-coach.tsx`, `src/types/conversations.ts`, `src/services/conversations.ts`.

## Start

```ts
setSession(payload.session);
setCurrentQuestion(payload.initialQuestion);
toast.success("Coach ready", { description: payload.initialQuestion.text });
```

The prompt card renders when `currentQuestion` is truthy. The answer form renders when `session` is set. Those two checks are independent.

| HTTP `initialQuestion` | Toast description | Prompt card | Answer form | Submit |
| --- | --- | --- | --- | --- |
| Object with string `text` | That text | Shows `text` and optional `difficulty` | Shown | Works if stored `currentQuestion` is a non-empty string |
| Object with `text: ""` or no `text` | `""` or `undefined` | Card mounts, body blank | Shown | API **500** already completed (`currentQuestion` is `""` or `NULL`) |
| Non-empty string | `undefined` (strings have no `.text`) | Card mounts, body blank | Shown | API **500** already completed (stored `NULL`) |
| `""`, `0`, or `false` | `undefined` | Hidden, because the value is falsy | Shown | API **500** already completed (stored `NULL`) |
| Canned fallback object | Canned sentence | Shows the canned sentence | Shown | Works |

Restart replaces React state with the new session. It does not clear a previous blank card except by overwriting `currentQuestion`.

## Respond

```ts
setSession(payload.session);
setCurrentQuestion(payload.evaluation.nextQuestion ?? null);
```

`??` replaces only `null` and `undefined`. A missing `nextQuestion` hides the card. Any other value stays in state.

| HTTP `nextQuestion` | Prompt card | Answer form | Next submit |
| --- | --- | --- | --- |
| Object with string `text` | Shows that text | Shown | Works if the stored string is non-empty |
| Object with `text: ""` or no `text` | Card mounts, body blank | Shown | API **500** already completed |
| Non-empty string | Card mounts, body blank (`"Next question".text` is `undefined`) | Shown | API **500**. The server stored `NULL` because it read `.text` on the string. |
| Missing / `null` | Hidden | Still shown, because `session` is still set | API **500** already completed |
| `""`, `0`, or `false` | Hidden (falsy) | Still shown | API **500**. The server stored `NULL`. |

The evaluation toast uses `payload.evaluation.evaluation` as the description. History headings still read `response.question.text` on a string column, so they stay blank even when the live card is correct.

Submit stays disabled only while `userAnswer` is `""`. A whitespace-only answer enables the button and the API accepts it (`min(1)`, no trim).

`getConversation` is still unused, so a refresh drops this React state and does not reload `session.currentQuestion`.

## Related codepaths

- `src/components/modules/conversations/conversation-coach.tsx`
- `src/types/conversations.ts`
- `src/services/conversations.ts`
- `resume-tailor-api/src/modules/conversations/conversation.service.ts`
