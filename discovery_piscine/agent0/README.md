# Helper — Starter Files

This folder contains the files you need to complete the exercises.

## Contents

```
helper/
├── ex00/            Example file for Exercise 00: Persona
│   └── SKILLS.md    Example persona file — read it to understand the format.
│                    Do NOT submit this file. Create your own from scratch.
│
├── ex02/            Starter files for Exercise 02: The Wire
│   ├── article.py   Script that makes one API call and generates index.html
│   └── style.css    CSS file for the newsroom display
│
└── ex03/            Starter files for Exercise 03: Front Page
    ├── article.py   Script that makes two API calls (serious + satirical)
    └── style.css    CSS file for the newsroom display
```

## How to use these files

**For Exercise 02:**
1. Copy `ex02/article.py` and `ex02/style.css` into your `ex02/` submission folder.
2. Create a `.env` file in that folder with your API key (`GROQ_API_KEY=your_key_here`).
3. Edit the prompts inside `article.py` (look for the section marked `YOUR PROMPTS`).
4. Run it: `python3 article.py`

**For Exercise 03:**
1. Copy `ex03/article.py` and `ex03/style.css` into your `ex03/` submission folder.
2. Make sure your `.env` file is in that folder.
3. Edit the two prompts inside `article.py` (serious version and satirical version).
4. Run it: `python3 article.py`

The script always generates `index.html` automatically — you do not need to create it yourself.
