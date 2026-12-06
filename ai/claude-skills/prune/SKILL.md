---
name: prune
description: Remove merged worktrees, merged local branches and leftover Docker volumes from Carwow repos, after showing the plan.
disable-model-invocation: true
---

# Prune

Find what is safe to remove, show the plan, and remove it only after the user agrees. Anything with uncommitted or unpushed work stays: report it and move on.

With no argument, prune the current repo. With `all`, run every step in each git repo directly under `~/Work/Carwow`.

## 1. Find candidates

Run `git fetch --prune origin -q` first.

- **Worktrees:** `carwow worktree prune --dry-run` lists the worktrees whose branch GitHub shows as merged, and keeps those with uncommitted changes.
- **Branches without a worktree:** for each local branch other than the default branch and the checked-out ones, run `gh pr list --head <branch> --state all --json number,state`. A merged PR makes it a candidate. A closed unmerged PR, or no PR, keeps it unless the user names it.
- **Volumes:** `carwow worktree list` ends with "Volumes with no worktree" when a removed worktree left its volumes behind.

`carwow` prints version and COUNTRY notices. Leave them out of what you show.

## 2. Show the plan

List the worktrees, branches and volumes to remove, each with its PR number where it has one, then what you are keeping and why. Stop and wait for the go-ahead.

## 3. Remove

- **Worktrees:** `carwow worktree prune`. It removes each merged worktree with its volumes and its branch.
- **Branches:** `git branch -D <branch>`. Squash merges look unmerged to git, so `-d` refuses them; the PR state from step 1 is the check.
- **Volumes:** `docker volume rm <volume>`. If a volume is in use, a container started from that worktree still holds it: show the user what the container runs and ask before stopping it.

If a removal fails with "Permission denied", the worktree's empty `node_modules` or `tmp` folder carries a `deny delete` ACL (`/bin/ls -led <dir>` shows it). Show the fix before running it: `/bin/chmod -N` on both folders, remove the leftover folder, then remove its volumes and branch as above.

## 4. Report

One line per removal. Say that the commits of deleted branches stay on GitHub in their PRs.
