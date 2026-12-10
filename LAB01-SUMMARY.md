# Lab 01 · Git in practice: summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists the ones you missed.
- Paste REAL output from your terminal inside the ```text blocks. Trim long output, but don't edit it.
- "In your own words" answers: 2 to 4 sentences that explain why, not only what.
- Commit this file as you go, with a message such as: docs(summary): add step 2
-->

- **Name:** TODO
- **ID:** TODO
- **Repository:** TODO  <!-- https://github.com/<your-username>/cce5051-lab01-<your-id> -->
- **Git version:** TODO  <!-- output of: git --version -->

---

## Step 1 · Commits that tell a story

**`git log --oneline` after step 1:**

```text
35a7dda feat(events): add git practice workshop
2863a8a fix(events): correct the hackathon title
ac40a50 Initial commit
```

**`git diff` and `git diff --staged` both showed something different. In your own words, what does each one compare?**
**Difference between git diff and git diff --staged**

- `git diff` displays changes made to files that have not yet been staged using `git add`.
- `git diff --staged` displays changes that have been staged and are ready to be committed.

**Step 1 verification:**
- All four checks passed using `./scripts/check.sh step1`.
- The `.env` file is ignored by Git and was never committed.

## Step 2 · A commit hook the whole team shares

**What the hook did with each message** (write *accepted* or *refused*, and the reason it printed):

| Message | Result |
|---|---|
| `added new event` |Rejected – invalid format |
| `Feat: add an event` |Rejected – uppercase type |
| `feat(events): add a long list of every single event that the cloud club is planning for this term` |  |Rejected – exceeds 72 characters
| `fix(events): sort events by day` | 	Accepted |

**`git ls-files -s .githooks`:**

```text
100755 f1845b48b1ed39d203cf47119175dd655679eb40 0       .githooks/commit-msg
100755 2ad641e26e77b20a649455db5cb4717afbd69cfb 0       .githooks/pre-commit
```

**In your own words: why does a teammate who clones your repository not get your hooks automatically, and what one command do they need to run?**
Git tracks the hook files in the .githooks directory, but it does not automatically configure Git to execute them. Each teammate must configure the hooks path locally after cloning the repository.

The command they need to run is:

git config core.hooksPath .githooks

This tells Git to use the shared hooks stored in the repository's .githooks directory.
## Step 3 · A teammate pushes first

**The error `git push` printed when it was rejected:**

```text
! [rejected] main -> main (fetch first)
error: failed to push some refs
hint: Updates were rejected because the remote contains work that you do not have locally.
hint: This is usually caused by another repository pushing to the same ref.
hint: If you want to integrate the remote changes, use 'git pull' before pushing again.
```

**The conflict as Git left it in `events.py` (with the marker lines):**

```text
<<<<<<< HEAD
("Thu", "Placement talk"),
=======
("Wed", "Placement talk, 10 am, Room 101"),
>>>>>>> b4f3219...
```

**`git log --oneline --graph -5` after you pushed the merge:**

```text
|\  
| * b4f3219 feat(events): add time and room for the placement talk
* | 1054289 feat(events): add cloud club meetup time
|/  
* c49e78f docs(summary): add step 2
* 8ac1a9c build: share git hooks with the team
```

**In your own words: why was your push rejected, and why did `git pull` stop with a conflict instead of merging on its own?**
My push was rejected because my teammate had already pushed a new commit to the remote main branch, which was not present in my local repository. Git rejected my push to prevent overwriting the teammate's changes.

When I executed `git pull`, Git downloaded the remote changes but could not automatically merge them because both my teammate and I had modified the same line in events.py.

Git could not decide which version to keep, so it created a merge conflict. I manually resolved the conflict by combining the required changes, staged the resolved file using git add, and completed the merge using git commit.

Finally, I pushed the merged changes to GitHub successfully.

## Step 4 · A pull request

**Link to your merged pull request:** https://github.com/samikshawani1/samikshawani1-cce5051-lab01-261100670017/pull/1

**Who reviewed it, and what did they ask for?** I reviewed my own Pull Request because I was working individually. The review comment requested me to add a docstring explaining what the count() function returns. I addressed the feedback by adding the docstring:

"""Return the number of events."""

I replied to the comment and resolved the review conversation.

**`git log --oneline --graph -5` on main after `git pull`:**

```text
Already on 'main'
Your branch is up to date with 'origin/main'.
Already up to date.
*   b82b4e5 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from samikshawani1/feature/count
|\  
| * 889a66e docs(events): explain what count returns
| * 18db3fb feat(events): show how many events there are
|/  
* 47b7727 docs(summary): add step 3
*   4cf1ab5 Merge branch 'main' of https://github.com/sam
ikshawani1/samikshawani1-cce5051-lab01-261100670017
|\  
(END)
```

## Step 5 · A release, and which workflow you used

**`git show v1.0.0 --stat` (first 12 lines are enough):**

```text
tag v1.0.0
Tagger: samikshawani1 <samikshawani1@gmail.com>
Date:   Thu Dec 10 16:26:09 2026 +0000

Release 1.0.0

commit b82b4e5792e71fedcccb4eccc251c37fa4892daa (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD)
Merge: 47b7727 889a66e
Author: Samiksha Wani <samikshawani1@gmail.com>
Date:   Thu Dec 10 21:51:13 2026 +0530

    Merge pull request #1 from samikshawani1/feature/count
```

**Which workflow did this repository follow today: trunk-based development, GitHub flow or GitFlow? Give two facts from your history that show it.**
This repository followed GitHub Flow.

Two facts from the Git history that support this are:

1. A separate feature branch, `feature/count`, was created to develop the event-counting functionality.
2. A Pull Request (#1) was created, reviewed, updated, and then merged into the main branch.

**A team ships a desktop app once every three months, and shops keep using old versions for a year. Which workflow would you choose for them, and why?**
I would choose GitFlow because the desktop application has scheduled releases every three months, and users continue using older versions for a year.

GitFlow supports separate release branches, allowing the team to stabilize and prepare a new release while continuing to maintain older versions. Hotfix branches can also be used to fix bugs in versions that are already released without disturbing ongoing development.

## Step 6 · Self-check

**Output of `./scripts/check.sh all`:**

```text
TODO
```

---

## If you finished early (optional)

<!-- Delete this section if you did not do it. -->

**Stretch A · main is protected. The error a direct `git push` to main printed:**

```text
TODO
```

**Stretch B · the commit `git revert` made, and why revert suits a branch others already pulled:**
TODO

## Use of AI tools

<!-- Say which tool you used and for what, or write "None". -->
TODO
