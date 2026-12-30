# SSAT Middle Level Practice Lab — Chapters 01–02 (pp. 9–53)

Interactive Middle Level SSAT reading comprehension, verbal reasoning, and visual communication-skills practice lab covering **Chapter 01: *Understanding Communication Skills* (pp. 9–26)** and **Chapter 02: *Speaking and Writing* (pp. 27–53)**.

- **Live Practice Lab:** https://ssat-communication-practice.vercel.app/
- **Visual Printable Study Guide:** https://ssat-communication-practice.vercel.app/study-guide.html
- **Instant Offline Download:** [Download ZIP](https://github.com/applequest2/ssat-communication-practice/archive/refs/heads/main.zip) → unzip → open `index.html`.

## What's Inside (v5.0 — Write & Coach AI Evaluation + Warm Parchment UI)
- **200 authentic 5-choice (A–E) SSAT questions** organized by **Chapter & Subchapter** (7 subchapters in Ch. 01 + 9 subchapters in Ch. 02), independently balanced at exact 20 each of A–E per chapter.
- **✍️ Dedicated `Write & Coach` Studio (36 Open-Ended Writing & Role-Play Challenges):**
  - Type your own theses, noise-free messages, active-voice rewrites, subject lines, and real-life role-play responses—and get structured coaching (**Score 1–3**, **What Worked**, **One Way to Level Up**, **Your Idea Polished**, **How They Decoded It** listener reaction, and **Checklist Review**) with live **Revise & Re-Evaluate** loops!
  - Powered by a secure Vercel serverless endpoint (`/api/evaluate`) backed by **Google Gemini** (`gemini-3.5-flash-lite` with automatic fallback)—plus an **Instant Local Communication Coach** that checks passive voice, Ear Test breath length, vague noise words, and `WIDLTO` cyberjargon offline even without an API key!
- **247 interactive follow-up steps across 200 questions** (including **47 multi-step Mastery Ladders**, **18 theme-aware visual SVG models** across **78 steps** & all **14 Visual Concepts**, **27 Draft & Compare**, **14 Quick Triage Sorts**, **9 Real-Life Comm Simulators** [with custom typed responses!], **8 Sequence Builders**, **11 Say-It-Aloud Coach drills**, and **154 Quick Retrieval Checks**).
- **Progress Saving & Backup:** Progress, streaks, Comeback Queue, Draft Notebook, Coach evaluations, and 84 Vocab flashcards save automatically in your browser (`localStorage`), with 1-click **Export / Import Progress (.json)** in `Review Hub → Progress & Backup` to move progress between devices.

## Enabling Live Gemini AI Coach on Vercel (3 Quick Steps)
1. Get a Gemini API key from **Google AI Studio** (`https://aistudio.google.com/apikey`) or your Google Cloud project's **APIs & Services → Credentials** (with Generative Language API enabled).
2. In **Vercel → Project Settings → Environment Variables**, add:
   - `GEMINI_API_KEY` = your Gemini API key *(required for live LLM coaching)*
   - `COACH_PASSCODE` = *(optional)* a short family word/PIN if you want to restrict AI evaluations on the public URL
   - `GEMINI_MODEL` = *(optional, defaults to `gemini-3.5-flash-lite` with automatic fallback)*
3. Click **Redeploy** once in Vercel. Every device opening `https://ssat-communication-practice.vercel.app/` will automatically show a green **● Gemini AI** indicator—no login or key pasting required on Liam's laptop!
