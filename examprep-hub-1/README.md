# EXAMPREP HUB — Smart Adaptive Exam Preparation Platform

> **Created by Dharaneedharan AM**  
> A scalable, production-ready EdTech platform engineered around the continuous learning cycle:  
> **Practice → Analyze → Identify Needs → Recommend → Practice Again → Improve**

---

## 🌟 Key Capabilities & Features

### 1. PYQ Data Integrity (Rule 1)
- Verified categorization badges:
  - `OFFICIAL PYQ`: Verified against official NTA or State Board archives
  - `PYQ-STYLE`: Exact exam pattern & syllabus match
  - `PRACTICE`: Standard curriculum practice
  - `DEMO`: Original verified demo content
- Full metadata for every item: Source, Exam, Year, Subject, Topic, Verification status, and Last updated date.

### 2. Smart Adaptive Question Bank (Rules 2 & 3)
- Real-time difficulty balancing (`Beginner`, `Intermediate`, `Advanced`).
- Adapts to the student's recent practice performance:
  - `< 50% accuracy`: Prioritizes foundational Beginner & concept practice
  - `50% – 75% accuracy`: Balanced Intermediate + application practice
  - `> 75% accuracy`: Challenging Intermediate + Advanced problems
- **No permanent labeling**: Uses respectful phrasing: *"Based on your recent practice..."*
- Prioritizes unseen questions; clearly notifies when all questions have been attempted.

### 3. Dynamic Exam Structure & Admin Stream Manager (Rule 4)
- Dynamic streams for **JEE Main**, **NEET**, **School 10th (SSLC)**, **School 12th (HSC)**, and **TNPSC**.
- Administrators can dynamically add or remove subjects and streams directly through the UI without code changes.

### 4. Practice Mode vs Mock Test Mode (Rules 12, 13, 15, 16)
- **Practice Mode**: Immediate feedback, step-by-step solutions, AI explanations, and bookmarking.
- **Mock Test Mode**:
  - Live countdown timer with sticky display
  - Interactive question palette with status tracking (Answered, Unanswered, Marked for Review)
  - Safe answer preservation in local storage
  - Automatic submission when the timer reaches 00:00
  - Dynamic scoring with negative marking applied **only** when configured for that exam.

### 5. Triple Wrong Answer Highlight & Dedicated "My Mistakes" (Rules 10 & 11)
- 3 clear answer states:
  - `✓ CORRECT` (Green border, badge & icon)
  - `✕ WRONG` (Red border, badge & icon)
  - `⊘ SKIPPED` (Neutral badge & icon)
- Dedicated **My Mistakes** section catalogs only genuinely incorrect attempts with 1-click "Practice Again" and "Remove from Mistakes". Skipped questions are never penalized as wrong.

### 6. Modular AI Assistant ("PrepAI Tutor") (Rules 6 & 7)
- Distinguishes between:
  - 🏷️ **Platform Information**
  - 💡 **General Educational Explanations**
  - 🏛️ **Official Exam Information** (with Source, Last Updated, and disclaimer)

### 7. Instant Zero-Dependency Pure SVG QR Code Generator
- Built-in QR Code generator written in pure JavaScript (no external CDN or internet dependency required).
- Generates a crystal-clear, high-resolution QR code that can be scanned by any phone camera to test or open the website on mobile devices.
- 1-click "Copy Link" and "Download QR Code SVG".

### 8. Bilingual & Theme Support (Rules 27 & 28)
- Complete English and தமிழ் (Tamil) bilingual support. Changing language preserves in-progress test answers.
- High-contrast Dark and Light modes.

---

## 🚀 How to Run Locally

Because EXAMPREP HUB has **zero runtime dependencies**, it runs immediately in any modern web browser:

1. Double-click `index.html` to open it in Chrome, Edge, Safari, or Firefox.
2. Or start a quick local server:
   ```bash
   npx serve .
   # or
   python -m http.server 5000
   ```
3. Open `http://localhost:5000` in your browser.

---

## 🌐 How to Publish Online in 1 Click

### Option 1: Vercel (Fastest — 30 seconds)
```bash
npx vercel
```
Follow the 3 quick prompts (hit enter for defaults) and you will receive a free, live HTTPS URL (e.g. `https://examprep-hub.vercel.app`).

### Option 2: GitHub Pages
1. Push this directory to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Initial release of EXAMPREP HUB"
   git branch -M main
   git remote add origin https://github.com/<your-username>/examprep-hub.git
   git push -u origin main
   ```
2. In GitHub, go to **Settings → Pages**.
3. Under *Branch*, select `main` and root `/`, then click **Save**.
4. Your site is live at `https://<your-username>.github.io/examprep-hub/`.

### Option 3: Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy --only hosting
```

---

## 🔒 Firebase Security Rules
Production-ready `firestore.rules` are accessible in the UI under **Admin & Streams → Firebase & Security Rules**.

---

## 👤 Author & Credits
**Created by Dharaneedharan AM**  
Platform Architect & Lead Developer
