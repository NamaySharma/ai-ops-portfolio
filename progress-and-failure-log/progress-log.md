# Progress Log

## Part A — Terminal, Git & GitHub Setup

### Terminal basics
- `cd <folder>` — move into a folder
- `cd ..` — go back one level
- `cd ~` — go to home folder
- `ls` — list files
- `ls -Force` — list files including hidden ones
- `pwd` — print where you are right now
- `mkdir <name>` — create a folder
- `New-Item <name>` — create a file

### Git setup
- `git config --global user.name "Name"` — set your identity
- `git config --global user.email "email"` — set your email
- `git init` — turn a folder into a Git repo (creates `.git/`)
- `git remote add origin <url>` — connect local repo to GitHub

### Git rhythm (every change)
1. Edit and save (Ctrl+S)
2. `git status` — see what changed
3. `git add <file>` — stage it
4. `git status` — confirm it's staged
5. `git commit -m "message"` — snapshot it (quotes needed)
6. `git push` — send to GitHub

### .gitignore
- A file listing what Git should never track
- Must be saved to disk before Git reads it
- Won't work on files already tracked

### VS Code
- `code .` — open current folder in VS Code
- Ctrl+Shift+V — preview Markdown
- View → Terminal — open terminal inside VS Code

## Part B — Working with Claude Code

### Claude Code basics
- `! <command>` — run a command myself inside Claude Code
- `CLAUDE.md` — standing instructions Claude reads at the start of each session
- Be specific: say what I want in a file, or that I want it empty

### How a file reaches GitHub
- Saved file → staged (`git add`) → committed (`git commit`) → GitHub (`git push`)
- A commit stays on my computer until I push it
- Missing on GitHub? Check the commit first, then the push

## Part C — Project 1: Daily News Digest

### Data sources and parsing
- RSS feed = public URL with latest articles, no API key needed
- XML node converts RSS to JSON
- Split Out breaks the nested article array into individual items (path: `rss.channel.item`)

### Shaping and combining
- Set node keeps only the fields you need (title, description, link)
- Aggregate combines items back into one array
- `JSON.stringify()` turns an array into readable text inside an expression

### Email
- Gmail SMTP needs an App Password (myaccount.google.com → Security → App Passwords), not your normal password

### Constraints
- Self-hosted n8n only runs while Docker and the laptop are on

## Part D — Project 2: Job Tracker with AI Scoring

### Finding a data source
- Found WTTJ's public jobs API via the DevTools Network tab (Fetch/XHR filter)

### Memory and duplicates
- Data Table = memory between runs; dedup on a stable unique ID
- Filter vs If: Filter when you only need the items that pass

### Expressions and nodes
- Always Output Data keeps the chain going when a node returns nothing
- Execute Once stops a node from running once per incoming item
- `.all().map().includes()` checks whether a value is in another node's list

### AI output
- Structured Output Parser gives reliable JSON from the LLM
