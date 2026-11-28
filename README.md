# CamelCode Digital Transformation Tracker

Password-protected tracker for the CamelCode digital transformation.

- `index.html` is the app. It contains no project data.
- `data.json` holds all the data, encrypted with AES-256-GCM. The key is derived from the tracker password (PBKDF2-SHA256, 600,000 iterations). Without the password the file is unreadable, even though the repo is public.

## Turn on the site (one time)

Settings → Pages → Source: **Deploy from a branch** → `main` → `/ (root)` → Save.
After about a minute the tracker is live at `https://<owner>.github.io/<repo>/`.

## Viewing (manager)

Open the link and enter the password. The tracker is view-only and refreshes every 2 minutes.

## Editing

Each editor needs an editing token. The owner creates one per person: GitHub → Settings → Developer settings → Fine-grained tokens, with access to **only this repository** and **Contents: Read and write**. Name it after the person (e.g. "Tracker – Mohammed") so it can be revoked on its own.

The editor logs in, goes to **Data & settings**, enters their name and the token, and clicks Connect. The token stays in that browser only.

- Changes are encrypted and saved a few seconds after they're made.
- The activity log shows who changed what.
- If two people edit at the same time, the changes are merged. If both edit the same task, the later edit wins.
- Editors see each other's changes within a minute.

## Password

- Change it in **Data & settings → Tracker password** (owner only). Use 4–5 random words.
- Changing the password removes access for anyone who doesn't get the new one. Older commits stay encrypted with the old password.
- It can't be recovered if forgotten. Use **Export backup** regularly.
- Send the link and the password through different channels.
