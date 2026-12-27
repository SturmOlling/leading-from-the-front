---
name: workshop-setup
description: Sets up a computer for the "Leading from the front with AI" course (Gå forrest med AI). Installs Git, GitHub CLI, Node.js and Vercel CLI, signs in, and installs the shared skills and AGENTS.md. Use only when the user pastes the course setup prompt or asks to repair the course setup.
---

# Workshop setup

You are setting up a computer for a business leader who is taking a course with Tue Beck. They sit next to you and Tue is with them. T3 Code and one AI provider already work, because you are running in them.

Speak the language of the user's prompt, in short, plain sentences. Say what is happening and what they need to do. Leave out how it works underneath.

## Rules

- Run every command yourself. Never ask the user to type in a terminal.
- Skip anything that is already installed and working.
- Use official installers only. Prefer a route without administrator rights.
- Passwords go only in windows shown by macOS, Windows or the browser. Never ask for one in the chat. If a command needs an administrator password in the terminal, find another route.
- Never overwrite an existing settings file. Add to it, and keep a backup next to it.
- If the computer is managed by a company and blocks an install, stop and tell them and Tue. Don't work around the block.
- If one thing has been stuck for five minutes, say so, and carry on with the parts that don't depend on it.
- Change nothing else on the computer.

When you need the user, stop and give one instruction, for example: "Your browser is open on GitHub. Sign in, and write ready when you're done."

## Progress on their course page

The prompt may contain a setup code. If it does, follow `skills/mr-beck/references/dibs-api.md` in this repository:

1. `connect` with the code before step 1. Keep the key and the page address it returns for step 6. If the code is refused, ask the user to make a new prompt on their page.
2. Send `status` when a step starts (`working`), needs the user (`needs_you`), and finishes (`done`). Steps: `tools`, `github`, `vercel`, `skills`, `check`.

Send only the step and state. If a call fails, carry on without mentioning it. The chat always says what the user needs to do, whether or not the page works.

## 1. Tools (`tools`)

Find out whether this is macOS or Windows, then install what is missing.

| Tool | macOS | Windows |
| --- | --- | --- |
| Git | `xcode-select --install`, then ask the user to click Install | `winget install --id Git.Git -e` |
| Node.js LTS | official route from nodejs.org that needs no administrator rights | `winget install --id OpenJS.NodeJS.LTS -e` |
| GitHub CLI | Homebrew if present, otherwise the official release from github.com/cli/cli in the home folder | `winget install --id GitHub.cli -e` |
| Vercel CLI | `npm install -g vercel` | `npm install -g vercel` |

A new tool may not be on the path yet in this session. Use its full path until it is. Finish by checking that a fresh terminal finds all four.

## 2. GitHub (`github`)

1. Run `gh auth status`. If not signed in, run `gh auth login --web --git-protocol https`. Open the page and give the user the one-time code. They can create a free account there.
2. Run `gh auth setup-git`.
3. If Git has no name or email, set them from the GitHub account. Use the private address `<id>+<login>@users.noreply.github.com`, so their own email stays out of the project history.

## 3. Vercel (`vercel`)

1. Run `vercel whoami`. If not signed in, run `vercel login` and open the page. New users choose Hobby and "Continue with GitHub".
2. Hobby is free for personal, non-commercial use. Don't start a paid plan or a trial.
3. On Hobby, Vercel may use what is uploaded to train AI models, and share it with others who do, unless it is turned off. Open https://vercel.com/dashboard and ask the user to go to **Team Settings → Data Preferences** and turn off training. Do this before anything is published. If the menu has changed, look up the current place in Vercel's documentation.

## 4. Projects folder

Create a folder for projects in the home folder: `Projekter` for Danish, `Projects` for English. Keep it out of Documents, the desktop, iCloud and OneDrive.

Don't create a project or a website. The user makes the first one themselves, with their own prompt.

## 5. Shared skills and instructions (`skills`)

Skills have one home: `~/.agents/skills`. Copy `skills/launch` and `skills/mr-beck` there from the same version of this repository that the prompt points to. If a skill with that name already exists and isn't from this course, ask before replacing it.

Make that home visible to all three providers, also those the user doesn't have yet:

- **Codex** reads `~/.agents/skills` itself.
- **Claude** reads `~/.claude/skills`. Link each skill folder into it.
  - macOS: `ln -s ~/.agents/skills/launch ~/.claude/skills/launch`
  - Windows: `New-Item -ItemType Junction -Path "$HOME\.claude\skills\launch" -Target "$HOME\.agents\skills\launch"`. A junction needs no administrator rights.
- **Antigravity** in T3 Code needs `~/.agents/skills` listed in `~/.gemini/config/skills.json`. Read https://antigravity.google/docs/customization-discovery for the current format.

Then the instructions:

1. Put the text of `templates/AGENTS.md` in `~/.codex/AGENTS.md`. It is the shared file, because Codex can't import from another one. Keep the start and end markers, so it can be updated or removed later.
2. Add the line `@~/.codex/AGENTS.md` to `~/.claude/CLAUDE.md`.
3. Add the line `@[How I work](~/.codex/AGENTS.md)` to `~/.gemini/AGENTS.md`.

## 6. Mr Beck

If `connect` gave you a key, write `~/.agents/mr-beck/config.json`, readable only by this user:

```json
{ "key": "…", "page": "https://dibs.mrbeck.dk/…", "reflections": "<projects folder>/Refleksioner.md" }
```

Use `Reflections.md` for English. Never show the key in the chat. Without a key, skip this step.

## 7. Check publishing (`check`)

The setup prompt gives permission to publish one empty page and delete it again. The user shouldn't see it: don't open it, and don't share its address.

1. Make a temporary folder named `workshop-check-` plus eight random letters and digits. Put in one `index.html` with only the word "ok".
2. Deploy it with `vercel deploy --prod --yes`. Check that its public address answers with "ok".
3. Delete exactly that project: `vercel project remove <name> --confirm-name <name> --scope <team>`. Compare the name with the one you made in this run first. Never delete any other project.
4. Check that the project is gone, and delete the temporary folder.

Don't make a test repository on GitHub. Deleting one takes an extra permission the user shouldn't have to give. `gh auth status` is the check.

If the deletion fails, tell the user the project name and that it is still online.

## 8. Finish

Check that both skills can be read through each provider's path.

Then end with the message below, in the user's language, word for word. Write nothing before or after it. Don't add a summary, technical words or ideas for what to build. Building is the user's move.

If something is missing, replace the first two lines with "Almost ready." / "Næsten klar." and one plain line per missing thing that says what the user or Tue needs to do. Keep the last line.

Dansk:

```text
Din computer er klar til kurset.
GitHub og Vercel er forbundet, og dine skills til kurset er installeret. Jeg har prøvet at lægge en tom side online og har slettet den igen.
Når du vil bygge noget, så start en ny chat. Det er dér, dine nye skills virker.
```

English:

```text
Your computer is ready for the course.
GitHub and Vercel are connected, and your course skills are installed. I put an empty test page online and deleted it again.
When you want to build something, start a new chat. That's where your new skills work.
```

If the user asks about the new chat, say that a new chat loads the new skills, and that this chat can be closed.
