---
title: "Git: A Complete Beginner's Guide"
description: "A practical Git guide for developers: what it is, why you should use it, and every essential command you'll need on a daily basis."
pubDate: "2026-03-21"
heroImage: '../../../assets/blog/git-intro/git-logo.png'
tags: ['devops']
featured: false
---

## 1. What is Git and why does it exist?

Git came out in 2005, built by Linus Torvalds, the same guy who made Linux. The kernel was a huge project with a lot of people sending changes, and they needed a way to keep track of all of it. They were using BitKeeper, but a licensing fight forced them to look for something else. So Torvalds wrote his own. Very Linux of him.

Git spread through the developer community fast, and today it's the most used version control system in the world.

But what is a version control system, a VCS? A tool that tracks changes to your code over time and lets you go back to any earlier version. We've all had folders named like this:

- `final_project`
- `final_project_v2`
- `final_project_v2_REAL`
- `final_project_v2_REAL_THIS_TIME`

Git solves that problem.

![Meme proyecto final](/git-intro/tfg_meme_versiones.jpg)

Are there alternatives? Sure. **SVN** and **Mercurial** are the best known. Git became the standard because it's flexible and fast. The big difference with SVN is that SVN is **centralized**, with one server holding all the code, while Git is **distributed**: every developer has a full copy of the repo on their machine. That's why Git is faster and why you can work offline.

With Mercurial I found a post that compares them in a way I liked. It calls Git MacGyver: flexible and made of small pieces you can combine. Mercurial is James Bond: elegant and fast, but more rigid. If you're curious: [Git vs Mercurial: Please Relax](https://importantshock.wordpress.com/2008/08/07/git-vs-mercurial/).

### FAQ

**Do I need to know how to code to use Git?**
No. Git doesn't care about the language. You can use it with Python, JavaScript, Java, or even plain text files. All you need is a terminal.

**Are Git and GitHub the same thing?**
No, not at all. Git is the tool running on your computer. GitHub is a website where you host your repos. It's the difference between a Word document and Google Drive. We'll get into it in the next post.

**Is Git only for big projects?**
Not at all. I use it for small personal projects too. The moment you have more than one file and think about going back, it's already useful.

## 2. The 3 states of a file in Git

When you work with Git, a file can be in one of three states:

1. **Working Directory**: This is your regular folder where you edit files.
2. **Staging Area**: A "preparation zone" where you decide which changes will go into your next commit.
3. **Repository**: The permanent history. Once something is committed here, it's saved forever.

![Git states diagram](/git-intro/staging.png)

How do you move between them?

When you create or modify a file, it lives in the **Working Directory**. To tell Git you want that change in your next commit, you move it to the **Staging Area** with `git add`. Once everything you want is staged, you run `git commit` and it's saved in the **Repository**.

We'll see how to undo changes at each stage later, and how to avoid losing work in the process.

Think of packing a suitcase. Your clothes are on the floor (Working Directory), you fold them and put them in the bag (Staging Area), then you zip the bag shut (commit). The whole flow makes more sense with that picture in your head.

### FAQ

**Why does the Staging Area exist? Can't I just commit directly?**
It might seem like an extra step, but staging is what gives you precise control over what goes into each commit. Say you've edited 5 files but only want to commit 2 of them. Without staging, you'd have to commit everything or nothing.

**I ran `git add .` and I want to undo it, how?**
Use `git restore --staged .`. This unstages everything without touching the actual changes in your files. Nothing is lost.

## 3. Initial setup

```bash
# Set your name and email (they'll appear on every commit you make)
git config --global user.name "Your Name"
git config --global user.email "you@email.com"

# See your full current config
git config --list
```

The first thing you need to do before using Git is tell it who you are. Your name and email go into every commit, and that's what your teammates will see.

Adding `--global` applies the config to all Git repositories on your machine. Without it, the setting only applies to the current project. Handy if you want a different email for work and personal projects.

By default Git opens **Vim**, a terminal editor with a big reputation and a steep learning curve if you don't know it. The "how to exit Vim" question has millions of views on Stack Overflow for a reason. To switch to something friendlier like VS Code, run:

```bash
git config --global core.editor "code --wait"
```

Git will open that editor whenever it needs you to write something (like a commit message), and it'll wait until you close the tab before continuing.

### FAQ

**Is it mandatory to set name and email?**
Technically, Git will let you make commits without it, but the output looks messy and some team workflows may break. Just do it from day one.

**I'm stuck in Vim and I can't get out. Help!**
Type `:q!` and press Enter to exit without saving. If you want to save first, use `:wq`. Better yet, set VS Code as your editor with the command above and you'll never have to deal with Vim again.

## 4. Starting a project: `git init` and `git clone`

```bash
# Option A: Create a fresh repository from scratch
git init my-project
cd my-project

# Option B: Download an existing repository from GitHub
git clone https://github.com/username/repository.git
```

There are two ways to get started with Git on a project:

1. **`git init`**: Creates a brand new repository in your current folder. Use this when starting a project from scratch, or when you want to add Git to an existing codebase.
2. **`git clone`**: Downloads an existing repository from a remote server like GitHub. This is what you'll do most of the time when joining a project.

Both are valid depending on the situation. When you run `git init`, Git creates a hidden `.git` folder inside your project. That folder is the brain of the repository: it holds the entire history, the configuration, and everything Git needs. You'll never need to touch it, but if you delete it, you lose all your history.

By default, the remote repository your project is connected to is called **`origin`**. It's just an alias, a shorthand for the full URL so you don't have to type it every time.

### FAQ

**I ran `git init` in the wrong folder. How do I undo it?**
Just delete the `.git` folder it created: `rm -rf .git`. That removes the repository without touching your actual files. Heads up: if you already had commits in there, they're gone.

**Can I clone a private repo?**
Yes, but you need access. The most common ways to authenticate are via SSH or a GitHub personal access token. We'll cover that in the GitHub post.

## 5. The `.gitignore` file: what Git should never see

```bash
# Example .gitignore
node_modules/
.env
*.log
dist/
```

If there's one file every repo needs, it's the `.gitignore`. It tells Git which files and folders to ignore. Without it, it's very easy to commit things you shouldn't, like `node_modules/` (which can be hundreds of megabytes) or a `.env` file with your passwords and API keys.

You can find ready-made templates at [gitignore.io](https://gitignore.io) or in [GitHub's official gitignore repo](https://github.com/github/gitignore). If you create the repo directly on GitHub, it'll also offer to add one for you.

The things you don't want to commit usually fall into these categories:

1. **Environment and sensitive config**: `.env`, `config.local.js`, anything with passwords or API keys.
2. **Dependencies**: `node_modules/`, `vendor/`, etc. These are installed by your package manager, not committed.
3. **Log files**: Any runtime-generated `.log` files.
4. **OS-specific files**: `.DS_Store` (macOS), `Thumbs.db` (Windows), etc.
5. **Build or cache output**: `dist/`, `build/`, `.cache/`, etc.

The golden rule: **create your `.gitignore` before your first commit**. Fixing it after the fact is a pain.

### FAQ

**I accidentally committed my `.env`. What do I do?**
First, change any credentials that were in that file, because they're public now. Then run `git rm --cached .env` to stop tracking it and add it to your `.gitignore`. Removing it from the whole history is more work and needs tools like `git filter-repo`.

**Can I ignore a file that Git is already tracking?**
Adding it to `.gitignore` alone won't work once Git is already tracking a file. You first need to run `git rm --cached filename` to untrack it, then add it to `.gitignore`.

## 6. The daily workflow

### 6.1 Checking the status of your repo

```bash
git status
```

`git status` is probably the command you'll use more than any other in Git. Before doing anything, run it to see where your files stand. It shows you which files have been modified, which are staged, and which aren't being tracked at all.

The colors tell you what is going on:
- **Red**: The file has been modified or created but isn't staged yet.
- **Green**: The file is in the Staging Area and ready to commit.

![git status](/git-intro/git-status.png)

### 6.2 Adding changes to staging

```bash
# Stage a specific file
git add file.txt

# Stage all changes at once
git add .

# Interactively stage parts of a file (hunk by hunk)
git add -p file.txt
```

Once you've checked the status, `git add` moves changes into the Staging Area. There are a few ways to use it:

- `git add file.txt`: Stages a specific file.
- `git add .`: Stages everything that's been modified. Be careful, you might not always want to stage everything.
- `git add -p file.txt`: Stages individual chunks of a file interactively. Really useful when you've made several changes to one file but only want to commit some of them.

Most days you'll use `git add .`, but check with `git status` before committing so you know what you're actually including. That's why it's worth keeping your ignore file in order.

### 6.3 Making a commit

```bash
# Commit with a short inline message
git commit -m "feat: add login form"

# Open your editor to write a longer, more detailed message
git commit

# Quickly commit already-tracked files (skips git add)
git commit -am "fix: typo in README"

# Modify the last commit (message or add a forgotten file)
git commit --amend
```

With your changes staged, it's time to commit. A commit saves a snapshot of the project at that point. Use `git commit -m "message"` for a short message, or `git commit` on its own to write a longer one in your editor. The message matters: in three months you won't remember what "changes" meant.

Every commit has a unique ID called a **SHA**, a 40-character hash like `a1b2c3d4...`. You'll see them in `git log`, and you can use them to reference a specific commit in other commands.

For commit messages, I recommend the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) spec. It's a simple set of rules that makes your history much easier to read:
- `feat:` for a new feature
- `fix:` for a bug fix
- `docs:` for documentation changes
- `chore:` for maintenance tasks
- `refactor:` for code restructuring without changing behavior

And `git commit --amend` is your friend when you forgot a file or made a typo in the message. It modifies the last commit without creating a new one. Just don't use it if you've already pushed: you'd rewrite history and cause problems for your teammates.

### 6.4 Connecting to and pushing to a remote

```bash
# See which remotes your repo is connected to
git remote -v

# Push changes to the main branch
git push origin main

# The first time you push a new branch
git push -u origin my-branch
```

When you want to upload your commits to a remote (GitHub most of the time), you use `git push`. Before that, check which remote your repo is connected to with `git remote -v`.

`origin` is the default name Git gives to your remote. You can rename it, but everyone sticks with `origin`. When you run `git push origin main`, you're telling Git: push the commits from my local `main` branch to the remote called `origin`.

The first time you push a new branch you need the `-u` flag so Git knows which remote branch to track. From then on, a plain `git push` is all you need.

### 6.5 Pulling changes from the remote

```bash
# Download AND merge changes into your current branch (most common)
git pull

# Download only, without merging (to inspect first)
git fetch

# See what the fetch brought in before merging
git diff origin/main
```

In a team, other developers are constantly pushing changes to the remote. To download those changes and merge them into your branch, use `git pull`. It's `git fetch` plus `git merge` in one step.

`git fetch` on its own just downloads the new information without touching your code. Useful when you want to see what others have done before merging. Once you've looked, you can merge them when you're ready.

The golden rule: **always run `git pull` before you start working in the morning**. That way you have the latest code and avoid pointless conflicts.

### FAQ

**I tried to `git push` and got an error. Why?**
Most likely someone else pushed changes to the remote since your last pull, so your local branch is behind. Run `git pull` first, then try pushing again.

**What happens if I `git pull` with uncommitted changes?**
Git will warn you and refuse to pull until you deal with your local changes. Your options are: commit what you have, or use `git stash` to set it aside temporarily, pull, then apply the stash back.

**What's the real difference between `git pull` and `git fetch`?**
`git fetch` downloads the information from the remote but doesn't touch your code. `git pull` does the same and then merges the changes automatically. If you want to review before merging, use `git fetch` followed by `git diff origin/main`.

## 7. Viewing your history

```bash
# Full commit history
git log

# Compact history (most useful)
git log --oneline

# Visual branch tree
git log --oneline --graph --all

# See the full changes in a specific commit
git show abc1234

# See who changed each line of a file, and when
git blame file.txt
```

The commit history is one of the best things Git gives you. It's a record of what changed, when, and who did it.

`git log` on its own is a lot to take in. `--oneline` condenses it to one line per commit, and `--graph --all` adds a visual tree of your branches. It looks cool and it genuinely helps you understand where things are.

![git log](/git-intro/git-log.png)

`git show` gives you the full diff of a specific commit. Just pass it the SHA: `git show abc1234`.

`git blame` shows who changed each line of a file and in which commit. Useful when you want to know why a line looks the way it does (and who to ask).

### FAQ

**The log has too much info. How do I filter it?**
You can filter by author (`--author="Name"`), by date (`--since="2 weeks ago"`), or search by message keyword (`--grep="fix"`). Example: `git log --oneline --author="Raul" --since="1 month ago"`.

**How do I go back to a previous commit without losing what I have now?**
Don't blindly use `git checkout`. The safest approach is to create a new branch from that commit: `git switch -c recovery-branch abc1234`. That lets you inspect the old code without touching your current branch.

## 8. Comparing changes with `git diff`

```bash
# See changes NOT yet in staging
git diff

# See changes that ARE already staged
git diff --staged

# Compare two specific commits
git diff abc1234 def5678

# Compare against main
git diff main
```

`git diff` shows you what's changed in your files. The output takes a moment to get used to:
- **Red lines** are removed content.
- **Green lines** are added content.

`git diff` looks at the Working Directory, while `git diff --staged` looks at what's already in the Staging Area.

A tip: VS Code and most other editors show this visually, with colors and gutter markers. If you use VS Code, the **GitLens** extension gives you a lot of extra history info right inside the editor.

### FAQ

**`git diff` shows nothing. Why?**
If you already ran `git add`, those changes are staged now. `git diff` without flags only shows unstaged changes. Use `git diff --staged` to see what's in the staging area.

**How do I compare my branch against `main` before merging?**
Use `git diff main..my-branch`. It shows exactly what you've changed relative to `main`, which is great for a quick review.

## 9. Undoing things without panic

### 9.1 Temporarily saving your work

```bash
# Stash your current changes to switch tasks
git stash

# Bring them back
git stash pop

# List everything in the stash
git stash list
```

You're halfway through a feature when someone asks you to fix an urgent bug on another branch. You don't want to commit half-done work. `git stash` saves what you have in a temporary stack, you switch branches, fix the bug, and when you come back you pop the stash. Like pausing a game and picking it up later.

### 9.2 Reverting changes

```bash
# Discard changes to a file in the Working Directory
git restore file.txt

# Unstage a file (keeps your changes intact)
git restore --staged file.txt

# Tell Git to stop tracking a file (without deleting it from disk)
git rm --cached file.txt
```

This is the section that scares people the most at the beginning. The fear of breaking something and losing work is real. But Git has ways to undo almost anything.

The safest command is `git restore`. It throws away changes to a file in the Working Directory and leaves the commit history alone, but be careful: what you discard from the file doesn't come back. If you want to unstage something without losing your changes, use `git restore --staged`. And if you want Git to stop tracking a file without deleting it from disk, `git rm --cached` is the command (very handy when you forgot to add it to `.gitignore`).

### FAQ

**I made a commit I shouldn't have. How do I undo it?**
It depends:
- If you haven't pushed it: `git reset --soft HEAD~1` undoes the commit but keeps the changes staged.
- If you want to scrap the changes too: `git reset --hard HEAD~1`. Careful, this deletes the changes.
- If you've already pushed and don't want to rewrite history: `git revert HEAD` creates a new commit that undoes the previous one.

**Does `git restore` permanently delete my changes?**
Yes. `git restore file.txt` discards uncommitted changes to that file and there's no undo. Always run `git status` first so you know exactly what you're about to throw away.

## 10. Branches: working in parallel

### 10.1 Creating and switching branches

```bash
# List all local branches
git branch

# Create a new branch
git branch my-feature

# Switch to a branch (modern syntax)
git switch my-feature

# Create and switch in one command
git switch -c my-feature

# Delete a branch (only if already merged)
git branch -d my-feature

# Force delete a branch
git branch -D my-feature
```

Branches are one of the most important ideas in Git. A branch is an independent line of development that lets you work on a feature without touching the main code. In a team, the rule is **never work directly on `main`**.

The usual setup looks like this:
- `main`: The production branch. Always stable and ready to deploy.
- `develop`: Integration branch where features are merged before going to `main`.
- `feature/name`: Where you do the actual work.

The modern command for changing branches is `git switch`. It's clearer than the classic `git checkout -b` you'll see in older tutorials. Both work the same, but `git switch` is easier to read.

![git branch](/git-intro/git-branch.png)

### 10.2 Merging branches with `git merge`

```bash
# Scenario: you want to merge "my-feature" into "main"
git switch main
git merge my-feature
```

When the feature is done, you merge it into `main`. Switch to the destination branch first, then run `git merge` with the branch you want to integrate.

There are two types of merge:
- **Fast-forward**: The branch you're merging is directly ahead of the destination, with no diverging commits. Git just moves the pointer forward and doesn't create a merge commit.
- **Merge commit**: There are diverging commits on both branches. Git creates a new commit that joins the two histories.

And here comes the dreaded **merge conflict**. A conflict happens when two branches have modified the same line of the same file. Git doesn't know which version is right, so it marks the file like this:

```
<<<<<<< HEAD
This is what your current branch has
=======
This is what the branch you're merging in has
>>>>>>> feature/my-feature
```

To fix it, open the file, pick the version you want (or combine both), delete the `<<<<`, `====`, and `>>>>` markers Git added, and run `git add` + `git commit`. It's not that bad after you've done it a couple of times.

![merge conflict](/git-intro/git-conflict.png)

### FAQ

**I made a bad merge and broke things. How do I undo it?**
If the merge has its own commit, you can revert it with `git revert -m 1 HEAD`. If it was a fast-forward and you haven't pushed yet, `git reset --hard HEAD~1` takes you back to where you were.

**When should I use `--no-ff`?**
When you want the history to show that a feature came from its own branch. With a fast-forward, the feature's commits get mixed into `main` and you lose the context. With `--no-ff`, it's clear which commits belong to which feature.

**The conflict looks massive. Where do I start?**
Use VS Code. When you open a conflicted file, it shows both versions in colors with buttons to accept one, the other, or both. Much easier than editing the raw `<<<<` markers by hand.

## 11. Intro to GitHub (→ see the full GitHub post)

```bash
# Connect your local repo to a GitHub repository
git remote add origin https://github.com/your-username/your-repo.git

# Push your code for the first time
git push -u origin main
```

Git and GitHub are two different things, even though a lot of people mix them up. **Git** is the version control tool running on your machine. **GitHub** is the web platform where you host your repos and collaborate with other developers.

To connect your local repo to GitHub:
1. Create a repository on GitHub (without initializing it with a README, to avoid conflicts).
2. Copy the repository URL.
3. Link your local project with `git remote add origin URL`.
4. Push your code with `git push -u origin main`.

In the next post we'll go deep into GitHub: Pull Requests, Issues, GitHub Actions, and more.

### FAQ

**Is GitHub free?**
The free plan covers everything you need to get started: unlimited public and private repos, and collaboration with other developers. Paid plans add things like more CI/CD minutes and enterprise features.

**Can I use an alternative to GitHub?**
Sure. **GitLab** and **Bitbucket** are the main ones. They all work on top of Git, so what you know transfers directly. GitHub is the most popular for open source, but GitLab has very good options if you want to self-host the platform.

## 12. Best practices and conventions

Now that the commands are out of the way, here are a few habits that will save you headaches:

- **Keep commits small and focused**: One commit is one logical unit of work. Avoid the classic "misc fixes" or "changes" commit messages.
- **Use Conventional Commits**: Prefixes like `feat:`, `fix:`, `docs:` make your history much more readable.
- **Never commit credentials**: No tokens, no API keys, no `.env` file. Even in a private repo, don't get into the habit.
- **`git pull` in the morning**: Before you start working, make sure the code is up to date.
- **Use branches for everything**: `main` should always be in a working state. All development happens in separate branches.
- **Review before staging**: Don't run `git add .` blindly. Run `git status` first so you know what you're adding.

### FAQ

**Our team doesn't use Conventional Commits. Does it matter?**
It's not mandatory, but you'll notice the difference when a project has been running for months and the history starts to matter. At least agree on some internal convention and stick to it.

**How many commits a day is normal?**
It depends on the work. I prefer small and frequent commits myself. There's no magic number. What matters is that each commit is one logical unit of work, not a dump of everything you did in 3 hours.

## 13. Advanced tips and pro flags

We're getting into the good stuff. These commands and flags won't come up every day, but when you need them, you really need them.

### Useful flags on commands you already know

```bash
# See only the file names changed in a commit (no full diff)
git show --name-only abc1234

# Log with relative dates and author info
git log --oneline --format="%h %ad %s" --date=relative

# Merge without fast-forward: forces a merge commit even when it's not needed
# Useful for keeping branch history visible
git merge --no-ff feature/my-branch

# Squash merge: flattens all branch commits into one
# Very clean for small pull requests
git merge --squash feature/my-branch

# Stash only the staged changes (leave unstaged changes alone)
git stash --staged

# Diff a specific file between two branches
git diff main feature/my-branch -- file.py

# Blame with line range
git blame -L 10,25 file.py
```

### `git cherry-pick`: grab a specific commit from another branch

`git cherry-pick` is one of those commands that once you discover it, you wonder how you lived without it. It copies a specific commit from any branch and applies it to the branch you're on, without doing a full merge.

```bash
# Apply a specific commit to your current branch
git cherry-pick abc1234

# Cherry-pick multiple commits at once
git cherry-pick abc1234 def5678

# Cherry-pick without auto-committing (leaves changes in staging)
git cherry-pick --no-commit abc1234
```

When to use it: you have a `feature/x` branch with 10 commits, but you only want one of them in `main`, say an urgent bug fix. Instead of merging the whole branch, you cherry-pick just that commit.

### `git restore --source`: grab a file from another branch or commit

This is a gem that not many people know about. Instead of copying a file from one branch to another by hand, you ask Git to do it:

```bash
# Restore a file as it is on another branch
git restore --source=feature/new-feature utils.py

# Restore a file as it was at a specific commit
git restore --source=abc1234 utils.py

# Restore ALL files as they were at a specific commit (without moving HEAD)
git restore --source=abc1234 .
```

Perfect for when you deleted something by mistake and you know it's still fine on another branch. You grab just the file you need instead of doing a merge or a cherry-pick.

### `git checkout <hash> -- .`: travel to a point in history without moving your branch

The syntax `git checkout <hash> -- .` copies the file state from that commit into your Working Directory and the staging area, **without moving your HEAD or changing branches**. You're visiting the past to recover files, but you stay on your current branch:

```bash
# Restore all files to how they were at that commit
git checkout abc1234 -- .

# Restore a single file from that commit
git checkout abc1234 -- src/utils/helpers.py
```

The difference from `git restore --source` is mostly syntax: `git checkout` is the classic form, while `git restore --source` is the modern, more explicit version Git recommends since 2.23. Both do the same thing.

> **Heads up**: after running this, your files will appear in staging with the changes from that commit. Run `git status` to see what changed and decide whether you want to commit it or not.

### Bonus: other useful commands worth knowing

```bash
# Summary of lines added/removed per file
git diff --stat

# Find which commit introduced a specific string
git log -S "function_name" --oneline

# Track the history of a specific function in a file
git log -L :function_name:file.py

# Undo the last commit but keep the changes staged
git reset --soft HEAD~1

# Remove untracked files from the Working Directory (use with care!)
git clean -fd
```

## 14. Cheat Sheet: all the commands at a glance

| Command | What it does |
|---|---|
| `git config --global` | Set name and email |
| `git init` | Create a new repository |
| `git clone <url>` | Download a repository |
| `git status` | See the current repo state |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage everything |
| `git commit -m "..."` | Create a commit |
| `git commit --amend` | Edit the last commit |
| `git push` | Upload commits to remote |
| `git pull` | Download and merge changes |
| `git fetch` | Download only (no merge) |
| `git log --oneline` | Compact commit history |
| `git log --oneline --graph --all` | Visual branch tree |
| `git show <sha>` | Full diff of a specific commit |
| `git diff` | Changes not yet staged |
| `git blame <file>` | Who changed each line, and when |
| `git stash` | Temporarily save work in progress |
| `git stash pop` | Restore stashed changes |
| `git restore <file>` | Discard local changes |
| `git restore --staged` | Unstage a file |
| `git rm --cached` | Stop tracking a file |
| `git branch` | List branches |
| `git switch -c <branch>` | Create and switch to a branch |
| `git merge <branch>` | Merge a branch |
| `git branch -d <branch>` | Delete a branch |
| `git remote -v` | See remote connections |

## 15. Conclusion and resources

That's the basics. You now have enough to get by with Git. The important part is practice: create your own repo, make commits, branches and merges. At first it feels like you have to memorize a pile of commands, but they become automatic faster than you'd expect.

In the next post we'll dig into GitHub: Pull Requests, Issues, GitHub Actions, and more.

Here are a few resources I've found useful:
- [Pro Git](https://git-scm.com/book/en/v2): The official Git book, free and very complete.
- [Learn Git Branching](https://learngitbranching.js.org): An interactive site for learning branches visually. Great for understanding merge and rebase.
- [Oh Shit, Git!](https://ohshitgit.com): Solutions to the most common Git mistakes, written with humor. Keep it handy.
