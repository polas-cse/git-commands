# 🐙 Git Commands — সম্পূর্ণ গাইড (A to Z)

> **লেখার উদ্দেশ্য:** এই ফাইলটা একবার পড়লেই Git-এর সব command সম্পর্কে crystal clear ধারণা হবে।
> **ভাষা:** Bangla + English mixed
> **কভারেজ:** Setup · Basics · Staging · Branching · Merging · Remote · Undo · Stash · Log · Advanced

---

## 📌 Git কী এবং কেন ব্যবহার করি?

Git হলো একটা **Distributed Version Control System (DVCS)**। তোমার code-এর প্রতিটা পরিবর্তনের ইতিহাস রাখে, team-এর সাথে collaborate করতে দেয়, এবং যেকোনো সময় আগের version-এ ফিরে যেতে দেয়।
> **মনে রাখো:** Git = Local। GitHub/GitLab = Remote (Git-এর cloud storage)।

---

## 📚 Table of Contents

1. [Setup & Configuration](#1-setup--configuration)
2. [Repository তৈরি](#2-repository-তৈরি)
3. [Staging & Committing](#3-staging--committing)
4. [Branching](#4-branching)
5. [Merging](#5-merging)
6. [Rebasing](#6-rebasing)
7. [Remote Operations](#7-remote-operations)
8. [Undoing Changes](#8-undoing-changes)
9. [Stashing](#9-stashing)
10. [Tagging](#10-tagging)
11. [Log & History](#11-log--history)
12. [Diff](#12-diff)
13. [Cherry-Pick](#13-cherry-pick)
14. [Submodules](#14-submodules)
15. [Git Aliases](#15-git-aliases)
16. [.gitignore](#16-gitignore)
17. [Git Hooks](#17-git-hooks)
18. [Advanced Commands](#18-advanced-commands)
19. [Quick Cheat Sheet](#19-quick-cheat-sheet)

---

## 1. Setup & Configuration

> প্রথমবার Git install করার পরে এই setup করতে হয়।

---

### `git config`

**কী করে:** Git-এর global বা local configuration set করে।

**তিনটি level:**
| Level | কোথায় save হয় | কোথায় apply হয় |
|-------|---------------|-----------------|
| `--global` | `~/.gitconfig` | সব repository |
| `--local` | `.git/config` | শুধু current repo |
| `--system` | `/etc/gitconfig` | সব user (system-wide) |

```bash
# নিজের নাম ও email set করো (সব commit-এ দেখাবে)
git config --global user.name "Polas Hossain"
git config --global user.email "polas@example.com"

# Default editor set করো
git config --global core.editor "code --wait"   # VS Code
git config --global core.editor "vim"           # Vim
git config --global core.editor "nano"          # Nano

# Default branch name set করো (main)
git config --global init.defaultBranch main

# Line ending handle (Windows-এ)
git config --global core.autocrlf true   # Windows
git config --global core.autocrlf input  # Mac/Linux

# Color output enable
git config --global color.ui auto

# সব config দেখো
git config --list
git config --list --global

# Specific config দেখো
git config user.name
git config user.email

# Config delete করো
git config --global --unset user.email
```

---

### `git help`

**কী করে:** যেকোনো command-এর documentation দেখায়।

```bash
git help commit        # Browser-এ full doc
git commit --help      # Same result
git commit -h          # Short summary (quick reference)
```

---

## 2. Repository তৈরি

---

### `git init`

**কী করে:** Current directory-কে Git repository বানায়। একটা `.git` hidden folder তৈরি হয় — এখানেই সব history store থাকে।

**কখন ব্যবহার করবে:** নতুন project শুরু করার সময়।

```bash
# Current folder-কে repo বানাও
git init

# Specific folder-কে repo বানাও
git init my-project

# Bare repository (server-এ রাখার জন্য — working directory নেই)
git init --bare my-project.git

# Output:
# Initialized empty Git repository in /path/to/project/.git/
```

---

### `git clone`

**কী করে:** Remote repository-র exact copy local machine-এ নামিয়ে আনে। সব history, branch, commit সহ।

```bash
# HTTPS দিয়ে clone
git clone https://github.com/username/repo.git

# SSH দিয়ে clone (recommended — password লাগে না)
git clone git@github.com:username/repo.git

# Custom folder name দিয়ে clone
git clone https://github.com/username/repo.git my-custom-name

# Specific branch clone করো
git clone -b develop https://github.com/username/repo.git

# Shallow clone — শুধু last N commit (বড় repo দ্রুত নামাতে)
git clone --depth 1 https://github.com/username/repo.git

# Submodule সহ clone
git clone --recurse-submodules https://github.com/username/repo.git
```

---

## 3. Staging & Committing

> Git-এর ৩টা area: **Working Directory** → **Staging Area (Index)** → **Local Repository**

---

### `git status`

**কী করে:** Working directory এবং Staging area-র current state দেখায়।

```bash
git status

# Short/compact format
git status -s
git status --short

# Output example:
# On branch main
# Changes to be committed:        ← Staged (সবুজ)
#   modified: src/UserService.java
#
# Changes not staged for commit:  ← Modified but not staged (লাল)
#   modified: pom.xml
#
# Untracked files:                ← নতুন file (লাল)
#   src/NewFeature.java

# Short format:
# M  src/UserService.java   ← Staged modified
#  M pom.xml               ← Unstaged modified
# ?? src/NewFeature.java   ← Untracked
```

---

### `git add`

**কী করে:** Working directory-র file গুলো Staging Area-তে নিয়ে যায়। Commit করার আগে এটা mandatory।

```bash
# Specific file add করো
git add src/UserService.java

# Multiple file
git add src/UserService.java src/OrderService.java

# Specific folder সব file
git add src/

# সব পরিবর্তন add করো (new + modified + deleted)
git add .
git add -A
git add --all

# শুধু modified এবং deleted (new file বাদ)
git add -u
git add --update

# Interactive mode — কোন কোন change add করবে manually বেছে নাও
git add -i
git add --interactive

# Patch mode — একটা file-এর specific part (hunk) add করো
git add -p src/UserService.java
git add --patch src/UserService.java
# তারপর: y=yes, n=no, s=split, e=edit, q=quit
```

---

### `git commit`

**কী করে:** Staging area-র সব change permanently Local Repository-তে save করে। প্রতিটা commit-এর unique SHA-1 hash থাকে।

**ভালো commit message-এর নিয়ম:**
- Present tense ব্যবহার করো: "Add feature" না "Added feature"
- ৫০ character-এর মধ্যে রাখো subject line
- Conventional Commits format follow করো

```bash
# Basic commit
git commit -m "Add user registration endpoint"

# Conventional Commits format
git commit -m "feat: add JWT authentication"
git commit -m "fix: resolve null pointer in OrderService"
git commit -m "docs: update API documentation"
git commit -m "refactor: extract validation logic"
git commit -m "test: add unit tests for PaymentService"
git commit -m "chore: update spring boot to 3.2.0"

# Multi-line commit message (subject + body)
git commit -m "feat: add equipment booking feature

- Customer can select date range
- System checks availability
- Sends confirmation email on booking

Closes #123"

# Editor-এ লিখো (বড় message-এর জন্য)
git commit

# Stage + Commit একসাথে (tracked file এর জন্য — untracked-এ কাজ করে না)
git commit -am "fix: correct phone validation regex"

# Empty commit (CI trigger করতে কাজে লাগে)
git commit --allow-empty -m "chore: trigger CI pipeline"

# Last commit-এর message পরিবর্তন করো (push করা না হলে)
git commit --amend -m "feat: add user registration with validation"

# Last commit-এ নতুন change যোগ করো (message রেখে)
git add forgotten-file.java
git commit --amend --no-edit

# Commit author পরিবর্তন করো
git commit --amend --author="Polas Hossain <polas@example.com>"
```

---

### `git rm`

**কী করে:** File কে Git tracking থেকে remove করে এবং delete করে।

```bash
# File delete করো এবং stage করো
git rm src/OldService.java

# শুধু tracking থেকে remove করো (file রেখে দাও)
git rm --cached src/secret.properties
git rm --cached -r target/   # Folder

# Force remove (modified file হলে)
git rm -f src/OldService.java
```

---

### `git mv`

**কী করে:** File rename বা move করে এবং automatically stage করে।

```bash
# Rename
git mv OldName.java NewName.java

# Move
git mv src/UserService.java src/user/UserService.java

# এটা essentially তিনটা কমান্ডের সমতুল্য:
# mv OldName.java NewName.java
# git rm OldName.java
# git add NewName.java
```

---

## 4. Branching

> Branch মানে code-এর আলাদা timeline। Main branch-কে না ছুঁয়ে নতুন feature develop করো।

---

### `git branch`

**কী করে:** Branch তৈরি, দেখা, rename, এবং delete করে।

```bash
# সব local branch দেখো
git branch

# সব remote branch দেখো
git branch -r

# সব branch দেখো (local + remote)
git branch -a

# নতুন branch তৈরি করো (switch হবে না)
git branch feature/user-login

# Branch rename করো
git branch -m old-name new-name
git branch -m feature/user-login feature/auth-login  # Current branch rename

# Branch delete করো (merged হলে)
git branch -d feature/user-login

# Branch force delete করো (unmerged হলেও)
git branch -D feature/user-login

# Remote branch delete করো
git push origin --delete feature/user-login

# Branch-এর last commit দেখো
git branch -v

# Merged branch গুলো দেখো
git branch --merged

# Unmerged branch গুলো দেখো
git branch --no-merged
```

---

### `git switch` / `git checkout`

**কী করে:** Branch switch করে।

> `git switch` হলো newer command (Git 2.23+) — শুধু branch switching-এর জন্য। `git checkout` older কিন্তু এখনো widely used।

```bash
# Branch switch করো
git switch develop
git checkout develop  # Same result

# নতুন branch তৈরি করে switch করো
git switch -c feature/payment-gateway
git checkout -b feature/payment-gateway  # Same result

# Remote branch থেকে local branch তৈরি করে switch করো
git switch -c feature/auth origin/feature/auth
git checkout -t origin/feature/auth  # Same result

# আগের branch-এ ফিরে যাও
git switch -
git checkout -  # Same result

# Specific commit-এ যাও (Detached HEAD state)
git checkout abc1234
git checkout HEAD~2  # 2 commit আগে

# Specific file-কে last commit-এর version-এ ফিরিয়ে আনো
git checkout -- src/UserService.java
git restore src/UserService.java  # Newer command
```

---

### Branching Strategy (Best Practice)

```
main          ←── Production-ready code সবসময়
  │
develop       ←── Integration branch
  │
  ├── feature/user-auth      ←── নতুন feature
  ├── feature/payment        ←── নতুন feature
  ├── bugfix/login-error     ←── Bug fix
  └── hotfix/critical-patch  ←── Production emergency fix
```

```bash
# Feature branch workflow
git switch develop
git switch -c feature/equipment-booking
# ... code লিখো ...
git add .
git commit -m "feat: add equipment booking API"
git push origin feature/equipment-booking
# GitHub-এ Pull Request তৈরি করো
```

---

## 5. Merging

> দুটো branch-এর history একসাথে করে।

---

### `git merge`

**কী করে:** অন্য branch-এর change current branch-এ নিয়ে আসে।

**তিন ধরনের merge:**

```
1. Fast-forward Merge (simple, linear history)
   main:        A─B
   feature:     C─D
   After:       A─B─C─D  (main এগিয়ে যায়)

2. Three-way Merge (creates a merge commit)
   main:        A─B─E
   feature:     C─D
   After:       A─B─E─M  (M = merge commit)
                  ↑
                  C─D

3. Squash Merge (all feature commits → one commit)
   feature:     C─D─E
   After:       A─B─CDE (single commit on main)
```

```bash
# Feature branch-কে current branch-এ merge করো
git switch main
git merge feature/user-auth

# Fast-forward avoid করো (always merge commit তৈরি করো)
git merge --no-ff feature/user-auth

# Squash — সব feature commit একটাতে compress করে stage করে
git merge --squash feature/user-auth
git commit -m "feat: add complete user authentication."

# Merge abort করো (conflict হলে)
git merge --abort

# Specific commit পর্যন্ত merge করো
git merge feature/auth~2  # feature/auth-এর 2 commit আগ পর্যন্ত
```

---

### Merge Conflict Resolve করা

```bash
# Conflict হলে এই অবস্থা দেখা যাবে:
<<<<<<< HEAD (current branch)
public String getName() { return fullName; }
=======
public String getName() { return firstName + " " + lastName; }
>>>>>>> feature/user-update (incoming branch)

# Steps:
# 1. Conflict file খুলে manually fix করো
# 2. Conflict marker গুলো (<<<, ===, >>>) মুছে দাও
# 3. Stage করো
git add src/User.java
# 4. Commit করো
git commit -m "merge: resolve conflict in User.getName()"

# অথবা tool দিয়ে
git mergetool         # Configured merge tool open করে
git mergetool --tool=code  # VS Code দিয়ে

# Conflict-এ কার version নেবে সিদ্ধান্ত নাও
git checkout --ours src/User.java    # Current branch-এর version রাখো
git checkout --theirs src/User.java  # Incoming branch-এর version রাখো
```

---

## 6. Rebasing

> Commit history পরিষ্কার রাখার জন্য। Branch-এর base পরিবর্তন করে।

---

### `git rebase`

**কী করে:** Feature branch-এর commits গুলোকে target branch-এর latest commit-এর পরে replay করে। Linear history তৈরি হয়।

```
Before rebase:
main:    A─B─C
feature: A─B─D─E

After: git rebase main (feature-এর উপর)
main:    A─B─C
feature:       D'─E'  (D, E replay হয়েছে C-এর পরে)
```

```bash
# main-এর উপর feature rebase করো
git switch feature/user-auth
git rebase main

# Interactive rebase — শেষ N commit edit করো
git rebase -i HEAD~3   # Last 3 commit নিয়ে কাজ করো
git rebase -i HEAD~5   # Last 5 commit

# Interactive rebase-এ commands:
# pick   = commit রাখো
# reword = commit রাখো কিন্তু message পরিবর্তন করো
# edit   = commit রাখো কিন্তু pause করো amend করার জন্য
# squash = আগের commit-এ মিলাও (message দুটো মিলবে)
# fixup  = আগের commit-এ মিলাও (message বাদ দাও)
# drop   = commit বাদ দাও
# exec   = shell command চালাও

# Rebase abort করো
git rebase --abort

# Rebase conflict fix করে continue করো
git rebase --continue

# Rebase skip করো (current commit বাদ দিয়ে)
git rebase --skip

# Specific branch-এর উপর rebase করো
git rebase --onto main feature-base feature-tip
```

> ⚠️ **সতর্কতা:** Push করা commit-এ rebase করো না — shared history rewrite হয়, team-এ সমস্যা হয়।

---

## 7. Remote Operations

---

### `git remote`

**কী করে:** Remote repository connection manage করে।

```bash
# Remote গুলো দেখো
git remote
git remote -v  # URL সহ

# নতুন remote add করো
git remote add origin https://github.com/username/repo.git
git remote add upstream https://github.com/original/repo.git  # Fork-এর original

# Remote URL পরিবর্তন করো
git remote set-url origin git@github.com:username/repo.git  # HTTPS → SSH

# Remote rename করো
git remote rename origin main-remote

# Remote remove করো
git remote remove upstream

# Remote-এর details দেখো
git remote show origin
```

---

### `git fetch`

**কী করে:** Remote থেকে সব নতুন change download করে কিন্তু local branch-এ merge করে না।

```bash
# Default remote (origin) থেকে fetch করো
git fetch
git fetch origin

# Specific branch fetch করো
git fetch origin develop

# সব remote fetch করো
git fetch --all

# Deleted remote branch গুলো prune করো
git fetch --prune
git fetch -p

# Fetch করার পরে দেখো কী এলো
git log origin/main..HEAD  # Local-এ কী আছে যা remote-এ নেই
git log HEAD..origin/main  # Remote-এ কী আছে যা local-এ নেই
git diff HEAD origin/main  # Difference দেখো
```

---

### `git pull`

**কী করে:** `git fetch` + `git merge` একসাথে। Remote থেকে আনে এবং merge করে।

```bash
# Default pull (fetch + merge)
git pull
git pull origin main

# Rebase দিয়ে pull (cleaner history)
git pull --rebase
git pull --rebase origin main

# Fast-forward only (merge commit ছাড়া)
git pull --ff-only

# Always rebase (config-এ set করো)
git config --global pull.rebase true
```

---

### `git push`

**কী করে:** Local commit গুলো Remote-এ পাঠায়।

```bash
# Current branch push করো
git push
git push origin main

# নতুন branch প্রথমবার push করো (upstream set করো)
git push -u origin feature/user-auth
git push --set-upstream origin feature/user-auth  # Same

# পরে শুধু
git push  # Upstream set থাকলে

# Force push (⚠️ Dangerous — shared branch-এ করো না)
git push --force
git push -f

# Safer force push (Remote যদি তোমার expected state-এ থাকে)
git push --force-with-lease   # ✅ এটা use করো, force-এর বদলে

# সব branch push করো
git push --all origin

# Tag গুলো push করো
git push --tags
git push origin v1.0.0  # Specific tag

# Remote branch delete করো
git push origin --delete feature/old-feature
git push origin :feature/old-feature  # Same (old syntax)
```

---

## 8. Undoing Changes

> সবচেয়ে গুরুত্বপূর্ণ section — ভুল করলে এখান থেকে বাঁচবে।

---

### `git restore` (Git 2.23+)

**কী করে:** Working directory বা Staging area-র change undo করে।

```bash
# Working directory-এর change বাদ দাও (last commit-এ ফিরে যাও)
git restore src/UserService.java
git restore .  # সব file

# Staging area থেকে unstage করো (working directory-র change রেখে)
git restore --staged src/UserService.java
git restore --staged .  # সব file

# Specific commit থেকে file restore করো
git restore --source=HEAD~2 src/UserService.java
git restore --source=abc1234 src/UserService.java
```

---

### `git reset`

**কী করে:** HEAD-কে নির্দিষ্ট commit-এ নিয়ে যায়। তিনটা mode আছে।

```
             Working Dir    Staging Area     Repository
--soft         ✅ রাখে           ✅ রাখে           ❌ undo হয়
--mixed        ✅ রাখে           ❌ unstage      ❌ undo হয়  (Default)
--hard         ❌ মুছে           ❌ মুছে           ❌ undo হয়
```

```bash
# Last commit undo করো (change staged থাকে)
git reset --soft HEAD~1
git reset --soft HEAD^  # Same

# Last commit undo করো (change unstaged থাকে) — DEFAULT
git reset HEAD~1
git reset --mixed HEAD~1

# Last commit undo করো (সব change মুছে যায়) ⚠️
git reset --hard HEAD~1

# Specific commit-এ যাও
git reset --hard abc1234

# Staging area clear করো (unstage সব)
git reset HEAD
git reset  # Same

# Remote-এ push করার আগে — যেকোনো reset OK
# Remote-এ push করার পরে — --hard করলে force push লাগবে (team জানাও)
```

---

### `git revert`

**কী করে:** Specific commit-এর change উল্টো করে নতুন commit তৈরি করে। History নষ্ট হয় না — এটা safe।

```bash
# Last commit revert করো
git revert HEAD

# Specific commit revert করো
git revert abc1234

# Commit message editor ছাড়া revert করো
git revert --no-edit HEAD

# Revert করো কিন্তু commit করো না (staging-এ রাখো)
git revert --no-commit HEAD
git revert -n HEAD  # Same

# Multiple commit revert করো
git revert HEAD~3..HEAD  # Last 3 commit revert

# Merge commit revert করো
git revert -m 1 abc1234  # -m 1 = main parent
```

> ✅ `git revert` = Safe (নতুন commit তৈরি করে)
> ⚠️ `git reset --hard` = Dangerous (history মুছে দেয়)
> Shared/public branch-এ সবসময় `revert` use করো।

---

### `git clean`

**কী করে:** Untracked file এবং directory গুলো delete করে।

```bash
# কী delete হবে দেখো (actually delete করে না)
git clean -n
git clean --dry-run

# Untracked file delete করো
git clean -f

# Untracked directory সহ delete করো
git clean -fd

# .gitignore-এ থাকা file-ও delete করো
git clean -fdx

# Interactive mode
git clean -i
```

---

## 9. Stashing

> কাজ মাঝপথে রেখে অন্য branch-এ যেতে হলে stash কাজে আসে।

---

### `git stash`

**কী করে:** Current uncommitted change গুলো temporarily আলাদা করে রাখে।

```bash
# Current change stash করো
git stash
git stash save "WIP: user authentication feature."

# Untracked file সহ stash করো
git stash -u
git stash --include-untracked

# .gitignore file সহ stash করো
git stash -a
git stash --all

# Stash list দেখো
git stash list
# Output:
# stash@{0}: WIP: user authentication feature
# stash@{1}: On develop: payment integration half done

# Stash apply করো (stash list-এ রেখে দেয়)
git stash apply          # Latest stash
git stash apply stash@{1}  # Specific stash

# Stash apply করো এবং list থেকে remove করো
git stash pop            # Latest stash
git stash pop stash@{1}  # Specific stash

# Stash-এর content দেখো
git stash show           # Summary
git stash show -p        # Detailed diff
git stash show stash@{1}

# Stash থেকে নতুন branch তৈরি করো
git stash branch feature/new-branch stash@{0}

# Specific stash delete করো
git stash drop stash@{1}

# সব stash clear করো
git stash clear
```

---

## 10. Tagging

> Release version mark করার জন্য।

---

### `git tag`

**কী করে:** Specific commit-এ একটা label দেয়। সাধারণত release version (v1.0.0) mark করতে ব্যবহার হয়।

**দুই ধরনের tag:**
- **Lightweight:** শুধু একটা pointer
- **Annotated:** নিজে একটা object — message, date, tagger info সহ (Recommended)

```bash
# সব tag দেখো
git tag
git tag -l "v1.*"  # Pattern দিয়ে filter

# Lightweight tag তৈরি করো
git tag v1.0.0

# Annotated tag তৈরি করো (recommended)
git tag -a v1.0.0 -m "Release version 1.0.0 — Initial production release"

# Specific commit-এ tag করো
git tag -a v1.0.0 abc1234 -m "Version 1.0.0"

# Tag-এর details দেখো
git show v1.0.0

# Tag push করো
git push origin v1.0.0     # Specific tag
git push origin --tags     # সব tag

# Tag delete করো (local)
git tag -d v1.0.0

# Tag delete করো (remote)
git push origin --delete v1.0.0
git push origin: refs/tags/v1.0.0  # Old syntax
```

---

### Semantic Versioning

```
 v1.2.3
  │ │ └── Patch: Bug fix
  │ └──── Minor: New feature (backward compatible)
  └────── Major: Breaking change

v1.0.0-alpha    → Alpha release
v1.0.0-beta.1   → Beta release
v1.0.0-rc.1     → Release Candidate
```

---

## 11. Log & History

---

### `git log`

**কী করে:** Commit history দেখায়।

```bash
# Default log
git log

# Compact one-line format
git log --oneline

# Graph সহ দেখো (branch visual)
git log --oneline --graph
git log --oneline --graph --all  # সব branch

# সুন্দর format
git log --oneline --graph --decorate --all

# Custom format
git log --pretty=format:"%h %an %ar %s"
# %h = short hash, %an = author name, %ar = relative date, %s = subject

# Last N commits
git log -5          # Last 5
git log --oneline -10  # Last 10, one-line

# Specific author
git log --author="Polas"
git log --author="polas@example.com"

# Date range
git log --after="2024-01-01"
git log --before="2024-12-31"
git log --after="2024-01-01" --before="2024-06-30"
git log --since="2 weeks ago."
git log --until="yesterday"

# Specific file-এর history
git log -- src/UserService.java
git log --follow src/UserService.java  # Rename track করে

# Commit message-এ search করো
git log --grep="payment"
git log --grep="feat:" --oneline

# Code-এ specific string-এর change দেখো (pickaxe)
git log -S "getUserById"      # String add/remove হয়েছে
git log -G "getUserById.*"    # Regex

# Branch comparison
git log main..feature/auth          # feature-এ আছে, main-এ নেই
git log feature/auth..main          # main-এ আছে, feature-এ নেই
git log main...feature/auth         # উভয়ের difference (symmetric)

# Stat সহ (কোন file কতটুকু পরিবর্তন)
git log --stat
git log --shortstat

# Patch সহ (actual diff)
git log -p
git log -p -3  # Last 3 commit-এর diff
```

---

### `git show`

**কী করে:** Specific commit, tag, বা object-এর details দেখায়।

```bash
# Last commit দেখো
git show
git show HEAD

# Specific commit দেখো
git show abc1234

# Specific file-এর specific commit
git show abc1234:src/UserService.java

# Tag details
git show v1.0.0

# Specific format
git show --stat HEAD     # Stat only
git show --name-only HEAD  # শুধু filename
```

---

### `git blame`

**কী করে:** File-এর প্রতিটা line কে কখন লিখেছে দেখায়।

```bash
# File-এর সব line annotate করো
git blame src/UserService.java

# Specific line range
git blame -L 10,25 src/UserService.java

# Whitespace ignore করো
git blame -w src/UserService.java

# Output:
# abc1234 (Polas Hossain 2024-11-10) public User findById(Long id) {
```

---

### `git reflog`

**কী করে:** HEAD-এর সব movement দেখায় — এমনকি `reset --hard` করলেও এখানে থাকে। Last resort হিসেবে হারানো commit উদ্ধার করা যায়।

```bash
# HEAD-এর সব movement দেখো
git reflog
git reflog show HEAD

# Branch-এর reflog
git reflog show feature/auth

# হারানো commit recover করো
git reflog        # হারানো commit-এর hash খোঁজো
git reset --hard abc1234  # সেই commit-এ ফিরে যাও
# অথবা
git checkout -b recovery-branch abc1234
```

---

## 12. Diff

---

### `git diff`

**কী করে:** Difference দেখায়।

```bash
# Working directory vs Staging area (unstaged change)
git diff

# Staging area vs Last commit (staged change)
git diff --staged
git diff --cached  # Same

# Working directory vs Last commit (সব change)
git diff HEAD

# Specific file
git diff src/UserService.java
git diff --staged src/UserService.java

# Branch comparison
git diff main feature/auth
git diff main..feature/auth  # Same

# Commit comparison
git diff abc1234 def5678

# Stat only (কোন file কতটুকু)
git diff --stat
git diff --stat main feature/auth

# Word-level diff
git diff --word-diff

# summary
git diff --name-only main feature/auth  # Changed file name
git diff --name-status main feature/auth  # A=Added, M=Modified, D=Deleted
```

---

## 13. Cherry-Pick

**কী করে:** অন্য branch থেকে specific commit(গুলো) বর্তমান branch-এ copy করে। পুরো branch merge না করে শুধু দরকারি commit নেওয়া যায়।

```bash
# Specific commit নাও
git cherry-pick abc1234

# Multiple commits নাও
git cherry-pick abc1234 def5678

# Range of commits নাও
git cherry-pick abc1234..def5678   # abc1234 বাদ, def5678 সহ
git cherry-pick abc1234^..def5678  # abc1234 সহ

# Commit করো না, staging-এ রাখো
git cherry-pick --no-commit abc1234
git cherry-pick -n abc1234  # Same

# Author info রাখো
git cherry-pick -x abc1234  # Original commit reference add করে message-এ

# Cherry-pick abort করো
git cherry-pick --abort

# Conflict fix করে continue করো
git cherry-pick --continue
```

---

## 14. Submodules

**কী করে:** অন্য Git repository-কে current repository-র ভেতরে nested করে রাখে।

```bash
# Submodule add করো
git submodule add https://github.com/org/library.git libs/library

# Submodule সহ clone করো
git clone --recurse-submodules https://github.com/username/repo.git

# Already clone করা repo-তে submodule initialize করো
git submodule init
git submodule update
git submodule update --init --recursive  # Nested submodule সহ

# সব submodule update করো
git submodule update --remote

# Submodule দেখো
git submodule status

# Submodule remove করো
git submodule deinit libs/library
git rm libs/library
rm -rf .git/modules/libs/library
```

---

## 15. Git Aliases

**কী করে:** Long command-গুলোর shortcut তৈরি করো।

```bash
# Alias set করো
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.sw switch
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 HEAD"
git config --global alias.unstage "restore --staged"
git config --global alias.undo "reset --soft HEAD~1"

# Use করো
git st          # git status
git co main     # git checkout main
git lg          # git log --oneline --graph --decorate --all
git undo        # Last commit undo (soft)

# Shell alias (bash/zsh ~/.bashrc বা ~/.zshrc-এ)
alias g='git'
alias gs='git status'
alias ga='git add .'
alias gc='git commit -m'
alias gp='git push'
alias gl='git pull'
alias glog='git log --oneline --graph --all'
```

---

## 16. .gitignore

**কী করে:** Git-কে বলে কোন file বা folder track করবে না।

```bash
# .gitignore file তৈরি করো (project root-এ)
touch .gitignore
```

```gitignore
# ── Java / Spring Boot ──────────────────────────
*.class
*.jar
*.war
*.ear
target/
.mvn/
!.mvn/wrapper/

# ── IDE Files ────────────────────────────────────
.idea/
*.iml
.vscode/
*.swp
*.swo
*.DS_Store

# ── Environment & Secrets ─────────────────────────
.env
.env.local
.env.production
application-local.properties
application-local.yml
*.key
*.pem
secrets/

# ── Logs ─────────────────────────────────────────
*.log
logs/
*.log.*

# ── Build Output ──────────────────────────────────
build/
dist/
out/
*.tmp

# ── Node.js (Frontend) ────────────────────────────
node_modules/
npm-debug.log*
yarn-error.log*

# ── Database ──────────────────────────────────────
*.db
*.sqlite
*.sqlite3

# ── OS Files ──────────────────────────────────────
Thumbs.db
Desktop.ini
```

```bash
# Already tracked file-কে ignore করো
git rm --cached src/secret.properties
git rm --cached -r target/
# তারপর .gitignore-এ add করো

# কোন rule-এর কারণে file ignore হচ্ছে দেখো
git check-ignore -v src/secret.properties

# Ignore হওয়া file গুলো দেখো
git status --ignored

# Global gitignore (সব repo-তে apply হবে)
git config --global core.excludesfile ~/.gitignore_global
```

---

## 17. Git Hooks

**কী করে:** Git event-এ (commit, push, merge) automatically script চালায়।

Location: `.git/hooks/` folder-এ।

```bash
# Available hooks:
# pre-commit      → commit-এর আগে (lint, test চালাতে পারো)
# commit-msg      → commit message validate করতে
# pre-push        → push-এর আগে (test চালাতে পারো)
# post-commit     → commit-এর পরে
# post-merge      → merge-এর পরে

# Example: pre-commit hook (Maven test চালাও)
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
echo "🔍 Running tests before commit..."
mvn test -q
if [ $? -ne 0 ]; then
  echo "❌ Tests failed! Commit aborted."
  exit 1
fi
echo "✅ Tests passed!"
EOF
chmod +x .git/hooks/pre-commit

# Example: commit-msg hook (Conventional Commits enforced)
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/bash
MSG=$(cat "$1")
PATTERN="^(feat|fix|docs|refactor|test|chore|style|perf|ci|build)(\(.+\))?: .{1,100}$"
if ! echo "$MSG" | grep -qE "$PATTERN"; then
  echo "❌ Invalid commit message format!"
  echo "   Use: feat|fix|docs|refactor|test|chore: description"
  echo "   Example: feat: add user registration endpoint."
  exit 1
fi
EOF
chmod +x .git/hooks/commit-msg
```

---

## 18. Advanced Commands

---

### `git bisect`

**কী করে:** Binary search দিয়ে কোন commit-এ bug আসলো খুঁজে বের করে।

```bash
# Bisect শুরু করো
git bisect start

# Current commit (buggy) mark করো
git bisect bad

# Known good commit mark করো
git bisect good v1.0.0
git bisect good abc1234

# Git automatically middle commit-এ checkout করবে
# Test করো, তারপর বলো:
git bisect good  # এই commit-এ bug নেই
git bisect bad   # এই commit-এ bug আছে

# Git automatically সমস্যার commit খুঁজে দেবে!

# Bisect শেষ করো
git bisect reset

# Automated bisect (script দিয়ে)
git bisect run mvn test  # Test pass = good, fail = bad
```

---

### `git worktree`

**কী করে:** একই repository-র multiple branch একসাথে different folder-এ checkout করে।

```bash
# নতুন worktree তৈরি করো
git worktree add ../hotfix-branch hotfix/critical-fix
git worktree add ../release-review v1.0.0

# Worktree list দেখো
git worktree list

# Worktree remove করো
git worktree remove ../hotfix-branch
git worktree prune  # Stale worktree clean করো
```

---

### `git filter-branch` / `git filter-repo`

**কী করে:** History rewrite করে — sensitive data (password, key) সব commit থেকে মুছতে।

```bash
# ⚠️ Nuclear option — সব history পরিবর্তন হয়
# git-filter-repo install করো (pip install git-filter-repo)

# Specific file সব history থেকে মুছো
git filter-repo --path src/secret.properties --invert-paths

# Sensitive string সব commit থেকে replace করো
git filter-repo --replace-text <(echo "OLD_SECRET==>REMOVED")
```

---

### `git archive`

**কী করে:** Repository-র snapshot export করে (without .git folder)।

```bash
# ZIP archive তৈরি করো
git archive --format=zip HEAD -o release.zip
git archive --format=zip v1.0.0 -o v1.0.0.zip

# tar.gz
git archive --format=tar.gz HEAD -o release.tar.gz

# Specific folder export করো
git archive HEAD src/ -o src-only.tar.gz
```

---

### `git shortlog`

**কী করে:** Author অনুযায়ী commit summary দেখায়।

```bash
git shortlog
git shortlog -s -n  # Sorted by count
git shortlog -s -n --all  # সব branch
```

---

### `git gc`

**কী করে:** Garbage collection — repository optimize করে।

```bash
git gc          # Normal cleanup
git gc --aggressive  # Deep cleanup (slower but better)
git gc --prune=now   # Unreachable objects এখনই prune করো
```

---

### `git sparse-checkout`

**কী করে:** বড় repository-র শুধু দরকারি folder checkout করো।

```bash
git sparse-checkout init
git sparse-checkout set src/main/java/com/example/service
git sparse-checkout list
git sparse-checkout disable
```

---

## 19. Quick Cheat Sheet

```
⚙️ SETUP
├── git config --global user.name "Name"   → নাম set করো
├── git config --global user.email "..."   → Email set করো
└── git config --list                       → সব config দেখো

📁 REPO তৈরি
├── git init                    → Current folder-কে repo বানাও
└── git clone <url>             → Remote repo copy করো

📊 STATUS & DIFF
├── git status                  → Current state দেখো
├── git status -s               → Compact format
├── git diff                    → Unstaged change দেখো
├── git diff --staged           → Staged change দেখো
└── git diff main feature       → Branch comparison

➕ STAGING
├── git add .                   → সব change stage করো
├── git add -p                  → Interactive (part by part)
└── git restore --staged .      → Unstage সব

💾 COMMIT
├── git commit -m "message"     → Commit করো
├── git commit -am "message"    → Stage + Commit (tracked only)
├── git commit --amend          → Last commit পরিবর্তন করো
└── git commit --allow-empty -m → Empty commit

🌿 BRANCH
├── git branch                  → Branch list
├── git branch -a               → সব branch (local+remote)
├── git switch -c feature/name  → নতুন branch তৈরি + switch
├── git switch main             → Branch switch করো
├── git branch -d feature/name  → Branch delete
└── git branch -D feature/name  → Force delete

🔀 MERGE & REBASE
├── git merge feature/auth      → Merge করো
├── git merge --no-ff feature   → Always merge commit
├── git merge --abort           → Merge cancel
├── git rebase main             → Rebase করো
├── git rebase -i HEAD~3        → Interactive rebase
└── git rebase --abort          → Rebase cancel

🌐 REMOTE
├── git remote -v               → Remote দেখো
├── git remote add origin <url> → Remote add করো
├── git fetch --all             → সব remote update
├── git pull                    → Fetch + Merge
├── git pull --rebase           → Fetch + Rebase
├── git push -u origin main     → First push (upstream set)
└── git push --force-with-lease → Safe force push

↩️ UNDO
├── git restore <file>          → Working dir change undo
├── git restore --staged <file> → Unstage করো
├── git reset --soft HEAD~1     → Commit undo (change staged)
├── git reset --mixed HEAD~1    → Commit undo (change unstaged)
├── git reset --hard HEAD~1     → Commit undo (সব মুছে) ⚠️
├── git revert HEAD             → Safe undo (নতুন commit) ✅
└── git clean -fd               → Untracked file delete

📦 STASH
├── git stash                   → Change temporarily save
├── git stash save "message"    → Named stash
├── git stash list              → Stash list দেখো
├── git stash pop               → Apply + Remove
├── git stash apply             → Apply (রেখে দাও)
└── git stash drop stash@{0}    → Specific stash delete

🏷️ TAG
├── git tag -a v1.0.0 -m "..."  → Annotated tag
├── git push origin --tags      → সব tag push
└── git tag -d v1.0.0           → Tag delete

📜 LOG
├── git log --oneline           → Compact log
├── git log --oneline --graph   → Branch graph
├── git log --author="Polas"    → By author
├── git log --grep="feat:"      → By message
├── git log -p                  → With diff
├── git show abc1234            → Specific commit
├── git blame file.java         → Line-by-line author
└── git reflog                  → HEAD movement history

🍒 ADVANCED
├── git cherry-pick abc1234     → Specific commit copy
├── git bisect start/good/bad   → Bug hunt (binary search)
├── git stash branch new-branch → Stash থেকে branch
└── git worktree add ../path    → Multiple checkout
```

---

## 💡 সবচেয়ে Common Mistakes

| ভুল | সঠিক |
|-----|-------|
| `main`-এ directly commit করা | Feature branch তৈরি করো |
| `git push --force` shared branch-এ | `--force-with-lease` use করো |
| Sensitive data commit করা | `.gitignore` আগে setup করো |
| `git reset --hard` push করার পরে | `git revert` use করো |
| `@Enumerated(ORDINAL)` এর মতো generic commit message | Conventional Commits follow করো |
| বড় file/binary commit করা | Git LFS use করো |
| Push করা commit-এ rebase | Never rebase shared branch |

---

## 🔑 SSH Key Setup (GitHub)

```bash
# SSH key generate করো
ssh-keygen -t ed25519 -C "polas@example.com"

# Public key copy করো
cat ~/.ssh/id_ed25519.pub
# এই key GitHub → Settings → SSH Keys-এ paste করো

# Connection test করো
ssh -T git@github.com
# Hi username! You've successfully authenticated.

# HTTPS থেকে SSH-এ switch করো
git remote set-url origin git@github.com:username/repo.git
```

---

## 📝 Conventional Commits Reference

```
feat:     নতুন feature
fix:      Bug fix
docs:     Documentation পরিবর্তন
style:    Formatting (semicolon, whitespace — code logic না)
refactor: Code restructure (feature add বা bug fix না)
test:     Test add বা fix
chore:    Build process, dependency update
perf:     Performance improvement
ci:       CI/CD configuration
build:    Build system পরিবর্তন
revert:   Previous commit revert

# Scope (optional):
feat(auth): add JWT refresh token
fix(api): handle null response from payment gateway

# Breaking change:
feat!: remove deprecated user API endpoints
feat(auth)!: change token format to JWT

# Body + Footer:
fix: resolve memory leak in connection pool

The connection pool was not releasing connections
after timeout. Fixed by adding explicit cleanup.

Closes #234
Reviewed-by: Polas Hossain
```

---
