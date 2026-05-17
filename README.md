# PBFORMATIF

Static web project for a student/teacher assessment portal built with HTML, Alpine.js, and Firebase.

## Hosting on GitHub Pages

This project can be hosted as a static site on GitHub Pages.

### Recommended steps

1. Create a new GitHub repository and push this folder.
2. In GitHub repo settings, enable GitHub Pages for the `main` branch and set source to `/ (root)`.
3. If you want the site at the root URL, rename `PBFORMATIF.html` to `index.html` or create a small `index.html` that redirects to `PBFORMATIF.html`.
4. Visit `https://<username>.github.io/<repo-name>/PBFORMATIF.html`.

## Security recommendation

### Firebase keys

- The Firebase client config (API key, authDomain, projectId, etc.) is public-facing by design.
- **Do not store any secret server keys, service account keys, or private credentials in the repo.**
- Secure your Firebase backend with proper Firestore / Realtime Database rules and storage rules.

### Gemini / future private keys

- Do not place a Gemini API key directly in the public HTML or GitHub repo.
- Use a separate backend or serverless proxy to call Gemini.
- Keep private keys out of the frontend code.

### Safe architecture for now

For first hosting on GitHub Pages:

- Keep this repo as a static frontend only.
- Do not commit `.env` or private keys.
- Use `.env.example` for local reference only.
- Add a backend later for Gemini / private API key usage.

## Files created

- `.gitignore` — ignores local env, OS files, node modules, build artifacts.
- `.env.example` — example variables for local development.
- `README.md` — this file.

## How to use `.env`

1. Copy `.env.example` to `.env` locally.
2. Fill values for your local or build environment.
3. Do not commit `.env` to git.

### Example

```env
FIREBASE_API_KEY=your_firebase_api_key
FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_project.appspot.com
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
FIREBASE_MEASUREMENT_ID=G-XXXXXXXXXX

GEMINI_API_KEY=your_gemini_key
GEMINI_API_ENDPOINT=https://api.your-backend.example.com/gemini
BACKEND_URL=https://api.your-backend.example.com
```

## Future enhancement

When you add Gemini integration later:

1. Build a backend endpoint for Gemini requests.
2. Keep `GEMINI_API_KEY` on the server only.
3. Call the backend from the frontend, not Gemini directly.

This is the safest path for hosting on GitHub Pages first and adding secure AI integration later.
