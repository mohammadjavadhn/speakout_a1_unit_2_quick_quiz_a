# Speakout 3rd Edition A1 — Unit 2 Quick Quiz (Version A)

A zero-dependency, single-file offline exam web application designed for **in-class student-device testing** on phones, tablets, and laptops. Built for **Speakout 3rd Edition A1 — Unit 2 Quick Quiz (Version A)**, it includes built-in inline SVG illustrations for all visual vocabulary items and runs completely offline in any modern browser.

---

## Key Features

### A1 Curriculum & Built-In Visuals
- **25 A1-Level Questions (A, B, or C)** across three diagnostic sections:
  - **Grammar** (10 items) — Present simple of *be* (`am / are / is`), possessive adjectives (`our / their / his`), and `Wh-` question words (`How old`, `When`, `Where`, `How`).
  - **Vocabulary** (10 visual items) — Numbers (`11–20`), common adjectives & opposites (`tired`, `happy and sad`, `hot and cold`, `easy and difficult`), and family/people (`father and daughter`, `baby`, `woman`, `man`), each paired with a crisp **inline SVG illustration** (no external image files required).
  - **How To** (5 items) — Everyday A1 conversational expressions (`Look at the time!`, `I'm not very well`, `How are things?`, `See you later`, `Are you OK?`).
- **Unique Per-Device Shuffling:** Both the 25 questions and their A–C answer choices are independently shuffled via the Fisher-Yates algorithm on every attempt to prevent copying.
- **15-Minute Countdown Timer:** Displays visual warnings at 3 minutes and 1 minute remaining, and auto-submits when time runs out.
- **Lightweight Exam Proctoring:** Tracks tab switches and app focus losses, displays a return warning toast, and disables text selection, right-click, and copy/paste during the active quiz.

### Mobile-First Exam Experience
- **Interactive Gap-Fill Cards:** Selecting an answer slots the word directly into the sentence blank so beginners read the full English sentence in context.
- **5×5 Question Navigator & Flagging:** Jump directly to any question, monitor progress, and flag questions for review.
- **Accessibility Controls:** Includes persistent **Light / Dark mode** and **Font Size (`A-` / `A+`)** controls (`14px`–`20px`).

### Verification, Mandatory Telegram Gate & Review
- **Offline SHA-256 Verification Receipt:** Generates a tamper-resistant 12-character code (`XXXX-XXXX-XXXX`) using pure-JavaScript SHA-256 (works reliably over `file://` and mobile storage).
- **Mandatory Telegram Group Sharing Gate:** Students must tap **Send Result to Telegram Group** (opening Telegram's group picker with their formatted receipt pre-filled and silently copied to the clipboard as backup) before unlocking the answer review.
- **Filterable Diagnostic Review:** Displays section bars for **Grammar (`/10`)**, **Vocabulary (`/10`)**, and **How To (`/5`)**, and unlocks an answer review with clear A1-friendly **Why?** explanations.

---

## How to Use in Class

### Option 1: Direct Offline File
1. Download `speakout_a1_u2_quick_quiz_a.html`.
2. Send the single HTML file to students (via Telegram, AirDrop, or classroom LMS).
3. Students open it on their phone or tablet, enter their **Full Name** (and optional **Class / Group**), and tap **Start Quiz**.
4. After submitting, students tap **Send Result to Telegram Group** to post their verified receipt to the class group and unlock their answer explanations.

### Option 2: Host with GitHub Pages
1. Upload `speakout_a1_u2_quick_quiz_a.html` (or rename a copy to `index.html`) to your repository.
2. Go to **Settings → Pages**, choose your main branch, and save.
3. Share the live link or QR code with your class.

---

## Sample Verification Receipt

```text
Speakout A1 — Unit 2 Quick Quiz (Version A)
----------------------------------
Student: Sara Mohammadi
Class: A1 Morning
Total Score: 23/25 — 92%
Grammar 9/10 | Vocabulary 9/10 | How To 5/5
Time Taken: 07:18
Tab Switches / Warnings: 0
Verification Code: 8B3D-4F1A-C92E
Teacher Hassani-Nejad
```

---

## Technical Overview

- **Stack:** Vanilla HTML5, CSS3 (CSS custom properties), Vanilla ES6+ JavaScript, and Inline SVG graphics.
- **Architecture:** Single self-contained file (`speakout_a1_u2_quick_quiz_a.html`) — zero frameworks, zero CDNs, zero external images.

---

## Author & Attribution

Created for classroom use by **Teacher Hassani-Nejad**.  
*Quiz items based on Pearson Speakout 3rd Edition A1 — Unit 2 Quick Quiz (Version A) for educational classroom assessment.*