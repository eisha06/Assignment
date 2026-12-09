# Telegramsphere Replication Study
**Course:** C4CSS — Computational Social Science  
**Assignment:** Methodology replication of Anastasi, Pilati & Lavorgna (2026)  
**Author:** [Your Name] — [Your Student ID]

---

## What this project does

Applies the methodology from Anastasi et al. (2026) to Italian **protest channels** instead of anti-vaccination channels.

Same 4 steps:
1. Seed channels selected by netnography
2. Snowball sampling via forwards, t.me links, @mentions
3. Lexicon-based relevance scoring
4. Longitudinal analysis and plots

---

## Seed channels chosen

| Channel | Followers | Why chosen |
|---------|-----------|-----------|
| `@italiainpiazza17` | ~4,245 | Shown in exam slide 5 — Italia in Piazza protest channel |
| `@movimento17ottobre` | ~19,200 | Shown in exam slide 6 — M1710 movement |

---

## How to run

### 1 — Get Telegram API credentials
- Go to https://my.telegram.org
- Log in → API Development Tools → Create New Application
- Copy your `api_id` and `api_hash`

### 2 — Create your `.env` file
Copy `.env.example` to `.env` and fill in your values:
```
API_ID=12345678
API_HASH=your_hash_here
```

### 3 — Install libraries
```
pip install -r requirements.txt
```

### 4 — Run the notebook
```
jupyter notebook notebook.ipynb
```

Run all cells top to bottom. First run will ask you to log in to Telegram.

---

## Files

```
notebook.ipynb              — main notebook with all code
README.md                   — this file
requirements.txt            — libraries needed
.gitignore                  — keeps secrets out of GitHub
.env.example                — template for your .env file
lexicon/protest_lexicon.txt — keywords used for scoring
data/                       — collected messages (not in GitHub)
plots/                      — generated charts
```

---

## What must NOT go to GitHub

- `.env` — contains your API keys
- `*.session` — contains your Telegram login
- `data/` — contains message content

All three are already in `.gitignore`.
