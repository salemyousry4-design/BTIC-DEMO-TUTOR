# BTIC: Break The Ice · AI Agent Tutor

**An offline multi-agent AI tutor that teaches from your own documents**, in Arabic or English, with the
exact page for every fact.

![BTIC answering a question with verified document text](screenshots/answer.png)

🎬 **Demo video:** [BTIC_demo.mp4](video/BTIC_demo.mp4) (the waits for the local model are fast-forwarded and marked on screen)

> This repository is a **showcase**: video, screenshots and how it works. The source code is private.
> The demo runs on a **fictional sample**, the *SK-100 training helicopter* operator's manual. Every
> system, number and procedure in it is invented.

## The problem
Manuals, procedures and course books are long, dense and in English. People study them alone, can't
ask questions, and general chatbots answer confidently even when the document says something else.
BTIC turns any PDF into a patient private tutor that **only says what the document says** and shows you
where it says it.

## Six agents, checked by code

| # | Agent | What it does |
|---|---|---|
| 1 | 🧭 **Planner** | Understands the question (Arabic or English, follow-ups included) and plans 1–3 searches |
| 2 | 🔎 **Researcher** | **Hybrid search**: keywords (BM25) + meaning (embeddings), merged with reciprocal rank fusion |
| 3 | 📋 **Extractor** | Picks the sentences that answer the question. **Code checks each one word for word against the document** |
| 4 | ✍️ **Instructor** | Explains simply, with the *why* and an everyday example, **only from the verified sentences** |
| 5 | 🛡️ **Reviewer** | Checks the draft line by line against the document. If it finds problems, the instructor rewrites |
| 6 | 🌐 **Translator** | Arabic answers, with numbers, terms and page citations **locked by code** |

```text
question ─► Planner ─► Researcher (BM25 + embeddings, rank fusion) ─► Extractor ─► code: verify quotes word for word
                                                                                         │
answer ◄─ Translator (numbers locked) ◄─ code: number + term guards ◄─ Reviewer ◄─ Instructor
```

**Guards written in code, not left to the model:**
- **Verified quotes first:** the document's own sentences are shown word for word, above the explanation.
- **Number guard:** a line with a number that is not in the source text is rewritten, then removed.
- **Term guard:** sentences naming a display or message that is not in the source are removed.
- **Translation check:** every number must survive the translation unchanged.
- **Honest "not found":** questions the document doesn't cover get "not in the document", not a guess.

## What you see in the demo
1. An English question → the six agent steps → verified text with page → a simple explanation and a check question
2. Click a page citation → the document opens on that page
3. *Simpler* → the same verified facts explained for a beginner
4. An Arabic question → an Arabic answer, with technical terms and numbers kept exactly as written
5. *Quiz me* → an interactive multiple-choice question with feedback
6. A question that isn't in the document → an honest "not in the document"
7. Lesson mode → a full structured lesson on a section

## Screenshots

| The six agents at work | Arabic answer, terms kept exact |
|---|---|
| ![agents](screenshots/agents.png) | ![arabic](screenshots/arabic.png) |
| **Interactive quiz** | **Honest "not in the document"** |
| ![quiz](screenshots/quiz.png) | ![not in document](screenshots/not-in-document.png) |
| **Lesson mode** | **Verified text + explanation** |
| ![lesson](screenshots/lesson.png) | ![answer](screenshots/answer.png) |

## Accuracy
A built-in exam asks fixed questions whose answers are known from the document. It checks the page
read, the key facts, the answer language, and an out-of-scope question. **Score on the sample: 10/10.**

## Private by design
Everything runs **on the user's machine**: a local model through Ollama (Qwen 2.5 7B, Aya Expanse 8B for
Arabic), local embeddings (nomic-embed-text) and a web server bound to `127.0.0.1`. No internet, no cloud,
no document leaves the computer. That makes it usable for confidential or controlled documents.

## Use it with your documents
BTIC is not tied to one subject. Give it your PDF (a manual, procedures, a handbook, a course book),
describe it in one config file, and it becomes a tutor for that document. The same engine is the
maintenance assistant inside **[Sky Sync AI](https://salemyousry4-design.github.io/skysync-ai-demo)**,
my offline fleet-readiness system. The SK-100 is the base model of its SK-100 series demo fleet.

## Tech
Python (standard-library HTTP server, streaming NDJSON) · Ollama · Qwen 2.5 7B · Aya Expanse 8B ·
nomic-embed-text · BM25 · NumPy · PyMuPDF · pywebview · vanilla JavaScript

---
Built by **Salem Yousry** · [GitHub](https://github.com/salemyousry4-design) ·
[LinkedIn](https://www.linkedin.com/in/salem-yousry-28655337b/)
