# 🏦 Bank Loan Processing — Python Escape Room

A gamified Python training app hosted on GitHub Pages with Firebase backend.

## 🎮 Features

| Feature | Details |
|---|---|
| Student Login | Firebase Email/Password Auth |
| 5 Escape Rooms | if, elif/else, nested if, for loop, while loop |
| Score Tracking | Base points + speed bonus + first-attempt bonus |
| Leaderboard | Live Firestore rankings |
| Certificates | Auto-generated, printable PDF |
| Progress Resume | Picks up where you left off |
| Demo Mode | No Firebase needed for quick preview |

## 🚀 Deployment in 10 Minutes

### Step 1 — Fork / Create GitHub Repo
```bash
git init bank-escape-room
cd bank-escape-room
# copy index.html, firebase-config.js, README.md into this folder
```

### Step 2 — Create Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. **New project** → give it a name → Continue
3. **Authentication** → Get Started → Email/Password → Enable → Save
4. **Firestore Database** → Create database → Start in test mode → Choose region → Done
5. **Project Settings** (gear icon) → Your apps → `</>` Web → Register app
6. Copy the `firebaseConfig` object

### Step 3 — Configure `firebase-config.js`
Edit `firebase-config.js` and fill in your keys:
```js
window.FIREBASE_CONFIG = {
  apiKey:            "AIzaSy...",
  authDomain:        "my-project.firebaseapp.com",
  projectId:         "my-project",
  storageBucket:     "my-project.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123:web:abc"
};
```

### Step 4 — Enable GitHub Pages
1. Push your repo to GitHub
2. Repo Settings → Pages → Source: `Deploy from branch` → `main` → `/ (root)`
3. Your site will be live at `https://YOUR-USERNAME.github.io/REPO-NAME`

### Step 5 — Firestore Security Rules (Recommended)
In Firebase Console → Firestore → Rules, paste:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /players/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      allow read: if request.auth != null;
    }
  }
}
```

## 📊 Scoring System

| Event | Points |
|---|---|
| Correct answer | 20 pts |
| Speed bonus (< 60s) | +10 pts |
| Speed bonus (< 120s) | +5 pts |
| First-attempt bonus | +5 pts |
| **Max per room** | **35 pts** |
| **Max total (5 rooms)** | **175 pts** |

## 🧩 Room Structure

| Room | Topic | Unlock Code |
|---|---|---|
| 1 — Eligibility Check | Basic `if` | `DOOR-101` |
| 2 — Credit Score | `if/elif/else` | `VAULT-202` |
| 3 — Nested Verification | Nested `if` | `SAFE-303` |
| 4 — Batch Processing | `for` loop | `QUEUE-404` |
| 5 — Document Follow-up | `while` loop | `LOAN-APPROVED` |

## 🗄️ Firestore Data Model

Each student document stored at `/players/{uid}`:
```json
{
  "name": "Alex",
  "email": "alex@gmail.com",
  "score": 125,
  "roomsCompleted": [1, 2, 3],
  "startTime": 1718000000000,
  "totalTime": 900000,
  "lastUpdated": "Timestamp"
}
```

## 🆓 Firebase Free Tier Limits

| Resource | Free Limit | Typical Classroom Use |
|---|---|---|
| Auth users | Unlimited | ✅ |
| Firestore reads | 50,000/day | ✅ (30 students) |
| Firestore writes | 20,000/day | ✅ |
| Firestore storage | 1 GB | ✅ |

The free tier comfortably handles a classroom of 30–100 students.

## 📁 File Structure
```
/
├── index.html          ← Main app (single file)
├── firebase-config.js  ← Your Firebase keys (fill in)
├── firestore.rules     ← Copy-paste into Firebase Console
└── README.md
```

## ⚠️ Security Note
`firebase-config.js` contains API keys. Firebase API keys are **safe to expose publicly** — they identify your project, not grant admin access. Security is enforced via Firestore Rules and Auth. Do NOT commit service account credentials.
