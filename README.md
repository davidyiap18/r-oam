# ROAM — Travel Companion

A mobile-first static travel companion hosted with GitHub Pages.

## Publish

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. The workflow deploys automatically on every push to `main`. You can also run it from **Actions → Deploy ROAM to GitHub Pages → Run workflow**.

After the first successful deployment, GitHub displays the site URL under **Settings → Pages** and in the workflow run.

## Privacy and storage

- This repository is public. The app and its embedded trip information are stored as encrypted ciphertext in four `roam-data-*.txt` files. `index.html` contains the unlock screen and encryption parameters. The unlock key is not stored in this repository.
- The bundle uses AES-256-GCM encryption with a PBKDF2-SHA-256-derived key. Decryption happens in the visitor's browser over HTTPS.
- After unlocking, itinerary edits, uploaded tickets and photos are stored in that browser's local storage. They are not synced to a server or automatically shared with other devices.
- Browser local storage is not encrypted. Do not store passport scans, payment-card details, passwords or other highly sensitive documents in the app. Use the app's export function to keep a backup.

The site is still publicly reachable; encryption protects the bundled trip content at rest in the repository, not the unlock key if it is shared or the data after it has been unlocked on a device.