---
name: launch
description: Puts the current project online. Checks it, suggests trying bigger changes on a branch first, saves it to GitHub, publishes it on Vercel and confirms it works. Use only when the user types /launch or clearly asks to publish, go live or put the project online. Never use it on your own initiative.
---

# Launch

The user has asked to publish. That is permission to save everything that belongs to this project and put it online. Work through the steps without asking, unless a step says stop.

Use the user's language and talk about what visitors will see. Leave out Git and Vercel terms unless they ask.

## 1. Look at what is going out

Read the changes since the last launch. Stop and explain in plain words if you find:

- a password, key or token
- customer data, or personal details about someone other than the user
- confidential company material
- something that will cost money or contact other people once it is live
- a large deletion the user hasn't asked for

Make sure `.env` files, keys and `.vercel` are ignored by Git and not uploaded.

**Payment.** If this launch adds payment, sales or ads for the first time, and the Vercel account is on Hobby, warn once and carry on. For example: "Heads up: Vercel's free plan is only for personal, non-commercial use, and Vercel can take a site down without notice. That's fine while you try things out, but as the business becomes real, move to the paid plan." Don't warn again for the same project.

## 2. Check that it works

Run the project's own build and tests. Open the main page and the parts that changed. Fix small mistakes that stop the launch. If a fix would change what the user has built, stop and ask.

## 3. Live, or on the side first?

A branch is a copy of the project where a change can be tried while the live version stays as it is.

Go straight to live, without mentioning branches, when this is the project's first launch, or when the change is small, finished and easy to undo.

Suggest a branch when something is already live and at least one of these is true:

- the change replaces or removes something people use
- the user is trying an idea, or sounds unsure
- it is only partly finished
- it changes sign-in, payment or how information is stored
- someone should see it before everyone else does

Ask once, say why in one sentence, and recommend one of the two. The user decides, and "live" is always a fine answer. If nobody else uses the project yet, lean towards live.

**Fit the explanation to what they know.** Look for the line about branches under "What I know" in `~/.codex/AGENTS.md`. No line means new.

- **New:** explain it through their own change. For example: "This replaces the booking form your customers use today. I can put the new one on a branch first. That's a copy with its own address, where you can try it while customers keep the old form. When you're happy, type /launch again and it goes live. Branch first, or straight to live?"
- **Tried it:** one short reminder. "Shall we take this on a branch first, so the live form stays as it is?"
- **Familiar:** "Branch or live?"

Update the line when it changes, and keep it to one line:

```markdown
## What I know

- Branches: tried it (2026-12-19)
```

It becomes **tried it** when they have had their first branch, and **familiar** when they have taken one all the way to live or thrown it away, or when they use the word correctly themselves. Create the heading after the course block if it's missing. Never move them back.

**If they choose a branch:**

1. Give it a short name in their words, such as `new-booking-form`. Commit and push it as in step 4, but leave `main` alone.
2. Publish it with `vercel deploy --yes`, without `--prod`, unless the push has already started a preview. Check that it works, and that the live address still shows the old version.
3. Give them the address. Vercel normally asks for sign-in on these, so only they can open it. If someone else needs to see it, ask how they want to share it. Don't turn the protection off yourself.
4. A branch copies the project, not its data. If both versions use the same database, say so, and don't let the trial change real data.
5. Stop here. Nothing is launched yet, so skip the rest.

**If they type `/launch` on a branch they chose earlier:** ask whether it should go live now or stay on the side with the latest changes. When it goes live, bring it into `main` and carry on. Afterwards, delete the branch only if everything in it is on `main`.

A branch that T3 Code or an AI made by itself is not a choice the user made. Bring it into `main` without mentioning it when that is straightforward. Otherwise stop and explain.

## 4. Save

- No repository yet: create a **private** one on GitHub, named after the project folder.
- Put the work on `main`, unless the user chose a branch.
- Commit only files that belong to this project. Describe the change in words the user would recognise.
- Push. Never force a push.

## 5. Publish

Note the address of the current live version first, so you can go back.

- First launch: link the folder to a new Vercel project with the same name. If that name belongs to another project, choose a new one.
- Look for a production deployment that the push has already started. If there is one, wait for it. Otherwise run `vercel deploy --prod --yes`. Never publish the same change twice.
- Don't start a paid plan, buy a domain or connect a paid service.

## 6. See that it is live

Open the public address without being signed in. Check that it shows the new version and that the main action works.

If it is broken, go back to the previous version with `vercel rollback`, say that you did, and fix the problem. On a first launch there is nothing to go back to, so say it isn't working yet.

Never say it is live before you have seen it.

## 7. Tell them

Give the full address and one sentence about what changed. On the first launch of a project, add that anyone with the address can see it.

Then, if `~/.agents/mr-beck/config.json` exists, follow "After a launch" in the `mr-beck` skill. If it doesn't, you are done.
