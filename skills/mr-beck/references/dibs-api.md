# Course page calls

`POST https://dibs.mrbeck.dk/api/workshop` with a JSON body. After `connect`, send the key as `Authorization: Bearer <key>`. Never put the key in an address, a file in a project, or the chat.

| `op` | Sends | Returns |
| --- | --- | --- |
| `connect` | `code` | `key`, `page`, `language` |
| `status` | `step`, `state` | `ok` |
| `today` | nothing | `course` (`active` or `ended`), `sessionNow`, `nextSession` (`startsAt`, `session`) or `null`, `unbooked`, `bookUrl` or `null` |
| `addProject` | `url`, `title` (80 characters at most), `description` (500 at most) | `ok`, `added` (false when the address was already there) |
| `addMilestone` | `text` (one line, 140 characters at most), `project` address (optional) | `ok` |
| `addReflection` | `text` (1500 characters at most), `project` address (optional) | `ok` |
| `disconnect` | nothing | `ok` |

`step` is `tools`, `github`, `vercel`, `skills` or `check`. `state` is `working`, `needs_you` or `done`. Addresses must start with `https://`.

## Answers that aren't 200

| Status | `error` | What to do |
| --- | --- | --- |
| 404 | `unknown_code` | The code is used, expired or mistyped. Ask the user to make a new prompt on their page. |
| 401 | `unknown_key` | The key is switched off. Stop calling, and carry on without the course page. |
| 409 | `ended` | The course is over. Go to "When the course is over" in the skill. |
| 409 | `too_many` | The page is full. Skip it. |
| 429 | `wait` | Too many today. Try again tomorrow. |
| 400 | `bad_request` | Check the fields above. |

## What the server guarantees

- A setup code works once, for one customer, and expires after 24 hours. A new code replaces an unused one. Once used, seeing it in a chat history gives nothing away.
- A key belongs to one customer. It can report setup steps, add to their page and read their next session. It can't read notes, transcripts, projects or contact details, and it can't book, move or delete.
- Only digests of codes and keys are stored. Tue can switch every key off from the desk.
- When the course has ended, adding is refused, but `today`, `status` and `disconnect` still answer, so the skill can say goodbye.
- The same project address twice and the same milestone twice change nothing. Reflections go to Tue as notes for the next session, at most ten a day.
