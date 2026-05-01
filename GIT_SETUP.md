# Git Setup Instructions
# Run these commands once in PowerShell/CMD from D:\Claude_Cowordk\AI Engineer\

## Step 1 — Initialize repo (run once)
```
cd "D:\Claude_Cowordk\AI Engineer"
git init
git branch -m main
git config user.name "Nimesh Yadav"
git config user.email "nimeshyadav780@gmail.com"
```

## Step 2 — First commit
```
git add .
git commit -m "feat: initial GenAI learning workspace setup

- 15-chapter roadmap (Foundations through Production)
- 4-week daily execution plan
- CLAUDE.md persistent session config
- Deep-dive prompt template (8-section format)
- Progress tracker
- .gitignore (protects .env, model weights, vector DBs)"
```

## Step 3 — Create GitHub repo and push
1. Go to github.com → New Repository
2. Name it: genai-engineer-journey
3. Set to PUBLIC (this is your portfolio)
4. Do NOT initialize with README (you already have one)
5. Then run:

```
git remote add origin https://github.com/YOUR_USERNAME/genai-engineer-journey.git
git push -u origin main
```

## Step 4 — Daily workflow (after each study session)
```
git add .
git commit -m "study(ch01): completed tokenization lab + quiz score 2/3"
git push
```

## Commit Message Convention
Use this format so your GitHub history tells a clear story:

study(ch##):   → completed a study guide or reading
lab(w##d##):   → completed a code lab
project(##):   → worked on a mini-project
fix:           → fixed something in a previous file
docs:          → updated tracker or README

Examples:
  study(ch02): transformer architecture deep-dive + Mermaid diagram
  lab(w01d05): tokenization experiment - PySpark vs LLM token costs
  project(01): pipeline documenter v1 - handles PySpark + SQL scripts
  study(ch06): embeddings + chromadb setup working

## IMPORTANT: Before every push, verify .env is NOT tracked
git status   ← .env should never appear here
```

## Delete this file after setup is complete
```
del GIT_SETUP.md
git add .
git commit -m "docs: remove setup instructions after init"
```
