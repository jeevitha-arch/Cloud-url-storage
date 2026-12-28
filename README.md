# Cloud URL Shortener

A cloud-based URL shortener built with **Firebase Hosting** and **Cloud Firestore**.
Paste a long URL, get a short link, and anyone opening that link is redirected to the original site. Every redirect is counted.

**Live demo:** https://url-shortener-cloud-5153c.web.app

## Features

- Generate a random 6-character short code (a-z, 0-9)
- Optional custom code (3-20 letters, numbers, `-` or `_`)
- Duplicate code detection
- URL validation (http/https only)
- Click counter stored in Firestore
- One-click copy button
- Hosted on Firebase Hosting with free HTTPS

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (ES modules) |
| Database | Cloud Firestore (NoSQL) |
| Hosting | Firebase Hosting |
| Tooling | Firebase CLI |

## How It Works

**Shortening**
1. User enters a long URL.
2. JavaScript validates it and generates a random code (or uses the custom one).
3. Firestore is checked for duplicates.
4. A document `urls/{code}` is saved with `long_url`, `clicks`, `created_at`.

**Redirecting**
1. User opens `/r/<code>`.
2. A rewrite rule in `firebase.json` serves `redirect.html`.
3. The page reads `urls/<code>` from Firestore, increments `clicks`, and redirects to `long_url`.

## Project Structure

```
url-shortener/
├── firebase.json        # Hosting config + /r/** rewrite rule
├── .firebaserc          # Firebase project alias
└── public/
    ├── index.html       # Home page (shorten form)
    ├── redirect.html    # Redirect handler
    └── 404.html
```

## Database Structure

Collection `urls`, document ID = short code

| Field | Type | Description |
|---|---|---|
| long_url | string | Original URL |
| clicks | number | Number of redirects |
| created_at | timestamp | Creation time |

## Setup

1. Install [Node.js](https://nodejs.org) and the Firebase CLI:
   ```bash
   npm install -g firebase-tools
   firebase login
   ```
2. Create a project at the [Firebase Console](https://console.firebase.google.com), enable **Firestore** and **Hosting**.
3. Register a web app and copy your `firebaseConfig`.
4. Paste your config into the `firebaseConfig` object in `public/index.html` and `public/redirect.html`.
5. Update `.firebaserc` with your project ID.
6. Deploy:
   ```bash
   cd url-shortener
   firebase deploy
   ```

## Security Note

Firestore was started in **test mode** for this college project, which expires after 30 days.
For production, add Firestore Security Rules and restrict writes.

## Future Scope

- Firebase Authentication (user login)
- Firestore Security Rules
- Cloud Functions for server-side 301 redirects
- QR code generation
- Link expiry and analytics dashboard

## Author

Made by jeevitha as a Cloud Computing course mini project.
