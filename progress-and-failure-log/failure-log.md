# Failure Log

A running record of my mistakes while building this portfolio, and what I learned from each one.

## 1. Forgot to save `.gitignore` before running `git status`

- **Date:** 2026-12-03
- **What happened:** I ran `git status` before saving `.gitignore`, so `.env` showed up as untracked.
- **Lesson:** Git reads the saved file on disk, not what's on screen.
