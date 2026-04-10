# Cryptography ALA Portfolio

A minimal, bright portfolio of three Active Learning Assignments (ALA) covering:
- **ALA 1** — Digital Signature System (RSA + SHA-256)
- **ALA 2** — SHA Hash Algorithm Comparison + Avalanche Effect
- **ALA 3** — HMAC Message Authentication (Sender & Receiver)

## Tech Stack

Pure HTML + CSS + Vanilla JavaScript. Zero dependencies, zero build step.
- Google Fonts (DM Sans, DM Mono, Syne)
- Web Crypto API for interactive demos

---

## 🔥 Deploy to Firebase Hosting

### Prerequisites
- Node.js installed
- Firebase account at [console.firebase.google.com](https://console.firebase.google.com)

### Steps

1. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

2. **Login to Firebase**
   ```bash
   firebase login
   ```

3. **Create a project** in Firebase Console (or use existing)

4. **Update `.firebaserc`** — replace `YOUR-FIREBASE-PROJECT-ID` with your actual project ID

5. **Deploy**
   ```bash
   firebase deploy
   ```

6. Your site will be live at:
   `https://YOUR-PROJECT-ID.web.app`

---

## 🐙 Deploy to GitHub Pages

### Steps

1. **Create a GitHub repository**
   ```bash
   git init
   git add .
   git commit -m "Initial ALA portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repo on GitHub
   - Settings → Pages
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
   - Click **Save**

3. Your site will be live at:
   `https://YOUR-USERNAME.github.io/YOUR-REPO/`

---

## File Structure

```
ala-project/
├── index.html      ← Landing page (links to all 3 ALAs)
├── ala1.html       ← Digital Signature System
├── ala2.html       ← SHA Hash Comparison
├── ala3.html       ← HMAC Authentication
├── shared.css      ← Shared styles for ALA pages
├── firebase.json   ← Firebase Hosting config
├── .firebaserc     ← Firebase project reference
└── README.md       ← This file
```

---

## Customising Student Info

In `index.html`, update the student card section:

```html
<div class="student-avatar">S</div>           ← Change initial
<h3>Student Name</h3>                          ← Your name
<p>Enrollment No. · Section — B</p>           ← Your details
<span>Information Security Lab</span>
<span>B.Tech CSE · Sem VI</span>
<span>Academic Year 2024–25</span>
```
