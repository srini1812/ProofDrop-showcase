# ProofDrop

**Only the wrong words change.** A document proofreader that keeps your formatting.

**[Clickable concept demo](https://proofdrop-app.vercel.app)** (sample data; includes features planned for later releases)

![Review screen](screenshots/Review.png)

## What it does
- Upload a **Word, text or Markdown** file
- Finds spelling, grammar and punctuation mistakes using rules and an AI model
- **You review every edit**, least certain first
- Download a clean copy or Word tracked changes
- The file is **verified before download**, so only the edits you accepted change
- Run the AI in the cloud or on **your own local model**

## How it works
Upload → Check → Review → Verify → Download

## Screenshots
| Upload and estimate | Review |
|---|---|
| ![New job](screenshots/NewJob.png) | ![Review](screenshots/Review.png) |
| **Verify** | **Change report** |
| ![Verify](screenshots/Verify.png) | ![Report](screenshots/Report.png) |

## Tech stack
Python, FastAPI, React, TypeScript, Supabase, Docker, Ollama, OpenRouter

## Roadmap
- **Release 1 (built):** Word, text and Markdown proofreading
- **Next:** more file formats, team features and a Word add-in

---
The source code is private. © 2026 Srinivas K M. All rights reserved.
