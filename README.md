# ProofDrop

**Only the wrong words change.** A document proofreader that keeps your formatting.

**🔗 [Try the concept demo: proofdrop-app.vercel.app](https://proofdrop-app.vercel.app/)** (sample data; includes features planned for later releases)

![Review screen](screenshots/Review.png)

## The problem
Chat tools return plain text and can break a document's layout or rewrite your sentences. ProofDrop fixes only what is wrong, inside your original file.

## What it does
- Upload a **Word, text or Markdown** file
- Finds spelling, grammar and punctuation mistakes using rules and an AI model
- **You review every edit**, least certain first
- Download a clean copy or Word tracked changes
- The file is **verified before download**, so only the edits you accepted change
- Run the AI in the cloud or on **your own local model**

## How it works
Upload → Check → Review → Verify → Download

```mermaid
flowchart LR
    A[Upload] --> B[Estimate] --> C[Rule check + AI check] --> D[You review] --> E[Verify] --> F[Download]
```

## Review made easy
- Every edit is marked **Sure**, **Check** or **Unsure**, with what found it
- Accept, reject, edit or undo with keyboard shortcuts
- Accept all sure fixes in one click
- Get a change report on screen or as CSV

## Built to be careful
- Links, emails, numbers and your glossary terms are locked
- Uploads are checked; password-protected files and files with macros are refused
- You see time and estimated AI cost before starting, with a daily spending cap
- Files are removed after a retention period (60 minutes by default)

## Who it's for
Students, job seekers, writers and small teams.

## Screenshots
| Upload and estimate | Review |
|---|---|
| ![New job](screenshots/NewJob.png) | ![Review](screenshots/Review.png) |
| **Verify** | **Change report** |
| ![Verify](screenshots/Verify.png) | ![Report](screenshots/Report.png) |

## Tech stack
Python, FastAPI, React, TypeScript, Supabase, Docker, Ollama, OpenRouter

## Roadmap
| Stage | Scope |
|---|---|
| Release 1 (built) | Word, text and Markdown proofreading with English (US and UK) |
| Release 2 | PowerPoint, Excel, PDF with OCR and older Office files |
| Release 3 | Team roles, comments and integrations |
| Release 4 | Word add-in and more languages |

---
The source code is private. © 2026 Srinivas K M. All rights reserved.
