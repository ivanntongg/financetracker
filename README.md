# InuJar

A personal savings and home-loan tracker: jars for the emergency fund, house fund and travel, payday logging, monthly check-ins, a monthly plan and a full history.

It is a single static `index.html` with no build step.

## Data

Data is saved in the browser first (localStorage), so the app works offline. Signing in with Google under **Settings > Account** also keeps a copy in Firebase, which each person can read and write only for themselves. If two devices change at the same time, the app asks which version to keep. No personal data is stored in this repo.

`fb.js` is the bundled Firebase Auth and Firestore Lite SDK. The Firebase config in `index.html` is a public identifier, not a secret: access is controlled by these Firestore rules:

```
match /users/{uid}/{rest=**} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
```

Use **Settings > Backup** to copy the data by hand.

## Install as an app

It's a PWA. On iPhone, open the site in Safari, tap Share, then Add to Home Screen. On Android or desktop Chrome, use the Install prompt. It opens full screen and works offline.

## Deploy

Import this repo in Vercel with the default settings (Framework Preset: Other, no build command, output directory `.`).
