# Plan

1) Confirm local context (branch, status, remotes) and verify SSH to GitHub works.
2) Fork `fishdan/AInit` to the authenticated GitHub account via `gh` (or instruct UI fallback).
3) Rewire remotes to use the fork over SSH (`origin` -> fork, `upstream` -> original).
4) Push the current branch to the fork and verify clean status.
5) Report remotes/branch/push results to the user.
