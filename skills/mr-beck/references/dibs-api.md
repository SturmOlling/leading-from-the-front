# Course page calls

**Status: proposed. Dibs doesn't answer these calls yet.**

`POST https://dibs.mrbeck.dk/api/workshop` with JSON. After `connect`, send the key as `Authorization: Bearer <key>`. Never put it in an address.

| `op` | Sends | Returns |
| --- | --- | --- |
| `connect` | `code` | `key`, `page`, `language` |
| `status` | `step`, `state` | nothing |
| `today` | nothing | `course` (`active` or `ended`), `sessionNow`, `nextSession` (`startsAt`, `title`) or `null`, `bookUrl` |
| `addProject` | `url`, `title`, `description` (500 characters at most) | nothing |
| `addMilestone` | `text` (140 characters at most), `project` address | nothing |
| `addReflection` | `text`, `project` address | nothing |
| `disconnect` | nothing | nothing |

`step` is `tools`, `github`, `vercel`, `skills` or `check`. `state` is `working`, `needs_you` or `done`.

## What the server must guarantee

- The setup code works once, for one customer, and expires after 24 hours. Once used, seeing it in a chat history gives nothing away.
- The key belongs to one customer. It can add to their page and read their next session. It can't read notes, transcripts, projects or contact details, and it can't book, move or delete.
- Only a hash of the key is stored. Tue can switch it off in the desk. It stops adding when the course ends, but `today` and `disconnect` still answer, so the skill can say goodbye.
- Adding the same address twice changes nothing.
- Text is shown as text, never as HTML. Calls are rate limited.
