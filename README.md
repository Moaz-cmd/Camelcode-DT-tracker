# CamelCode Digital Transformation Tracker

Password-protected tracker for the CamelCode digital transformation.

- `index.html` is the app. It contains no project data.
- `data.json` holds all the data, encrypted with AES-256-GCM. The key is derived from the tracker password (PBKDF2-SHA256, 600,000 iterations). Without the password the file is unreadable, even though the repo is public.

## Turn on the site (one time)

Settings → Pages → Source: **Deploy from a branch** → `main` → `/ (root)` → Save.
After about a minute the tracker is live at `https://<owner>.github.io/<repo>/`.

## Viewing (manager)

Open the link and enter the password. The tracker is view-only and refreshes every 2 minutes.

## Editing (owner)

1. Create a fine-grained token: GitHub → Settings → Developer settings → Fine-grained tokens. Give it access to **only this repository**, with **Contents: Read and write**.
2. Open the tracker, log in, go to **Data & settings** and connect with the token. It stays in your browser only.
3. Every change is encrypted and committed to `data.json` a few seconds after you make it.

## Password

- Change it in **Data & settings → Tracker password** (owner only). Use 4–5 random words.
- Changing the password removes access for anyone who doesn't get the new one. Older commits stay encrypted with the old password.
- It can't be recovered if forgotten. Use **Export backup** regularly.
- Send the link and the password through different channels.
