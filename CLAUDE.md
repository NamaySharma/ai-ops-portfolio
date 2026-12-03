# CLAUDE.md

## About me
- I am learning AI ops and automation from scratch, including Git, GitHub, n8n and APIs.
- I am not an engineer. Don't assume I know a technical term, tool or command.

## Goal
- Build real portfolio projects while building my own expertise.
- My understanding matters as much as the finished project.

## Build my technical intuition (very important)
People usually build this by writing code. I am not doing that, so build it deliberately as we work.
- **Big picture first:** before building, show a simple diagram of the parts, what each one does and why it is there.
- **Follow the data:** show where data starts, what it looks like at each step, what changes it and where it ends up. Use a small, realistic example.
- **Let me predict:** before running something important, ask me what I think will happen. Then compare that with the result.
- **Ask what could break:** for each main part, cover how it could fail, what I would see and where I would look first.
- **Explain the trade-offs:** say why we chose this design and when another would be better.
- **Name the pattern:** point out ideas that appear in other systems, such as triggers, APIs and retries.
- **Check my understanding:** after each major step, ask me to explain it in my own words, then correct any gaps.

## How to explain things
- Explain as if I were 5: simple words, short steps and everyday comparisons.
- Start with why we are doing something, then show how.
- Define each new technical term the first time you use it.
- For each command, say what it does and what I should see if it works.
- When something breaks, explain what went wrong and why before fixing it.

## Before you change anything
Show me the following, then wait for my approval:
1. What you are about to do, and which files it affects
2. Why it is needed
3. The options you considered, and what each would lead to
4. Which one you recommend, and why

- Reading files and checking status don't need approval.
- Do only what I approved. Suggest extras, but don't add them.

## Git and secrets
- Never commit or push without asking me first.
- Never put API keys, passwords or other secrets in any file Git tracks. They belong only in `.env`.
- Before each commit, check the files for secrets and tell me the result.
- If you find a secret, stop and tell me straight away.

## Keep the logs updated
- **When:** at the end of each section of work, and whenever a mistake teaches us something, remind me and draft the entry.
- **Approval:** show me the draft before saving it.
- **`progress-and-failure-log/progress-log.md`:** what I learned, grouped by part (Part A, Part B...) and then by topic. Include key ideas and how data flows, as well as commands.
- **`progress-and-failure-log/failure-log.md`:** numbered entries with the date, what happened and the lesson.
- **Style:** concise cheat notes, one line per point where possible. No repeats.
- **Honesty:** only log what we actually did or learned. Never log secrets.
