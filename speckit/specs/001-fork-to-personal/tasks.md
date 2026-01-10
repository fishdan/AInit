# Tasks

# Tasks: Fork to Personal

**Prereqs**
- [ ] T001 Git installed locally.
- [ ] T002 SSH keys configured and tested with GitHub (`ssh -T git@github.com` returns a greeting).
- [ ] T003 GitHub CLI (`gh`) installed and authenticated (`gh auth status`).

**Execution**
- [ ] T004 Confirm context: `git status` (branch + cleanliness) and `git remote -v`.
- [ ] T005 Ensure SSH works: `ssh -T git@github.com`; if it fails, pause and fix keys.
- [ ] T006 Create fork via CLI: `gh repo fork fishdan/AInit --clone=false --remote=false`; if `gh` missing, guide install or UI fork.
- [ ] T007 Set remotes to use fork over SSH:
  - Fetch username: `GITHUB_USER=$(gh api user -q .login)`
  - If `origin` points to `fishdan/AInit`, rename to `upstream`: `git remote rename origin upstream`
  - Add fork remote: `git remote add origin git@github.com:${GITHUB_USER}/AInit.git` (skip if exists)
  - Verify: `git remote -v` shows origin=fork SSH, upstream=fishdan/AInit SSH
- [ ] T008 Push current branch to fork: `git push -u origin HEAD`.
- [ ] T009 Verify clean state: `git status`; summarize remotes, branch, and push result for the user.

**Notes**
- Never force push.
- If remotes are already correct, skip rename/add but still verify and report.
