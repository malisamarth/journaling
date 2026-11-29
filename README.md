# Stillwater Journal

A calm journaling site set beside a lake. The colours, the 3D landscape (Three.js) and the dashboard follow the time of day: morning, afternoon, evening, night and late night.

Each person's journal is stored in **their own Google Drive**. There's no database and no server of yours in between.

## Features

- Five time-of-day themes that change on their own, plus a manual preview and a 48-second "watch a day go by" time-lapse.
- A Three.js scene with hills, trees, cottages, a shore road with cars and street lamps, and a dotted lake that ripples softly while you type. The sun and moon follow the real clock.
- A minimal editor: heading, bold, italic and images up front, with the rest under **More**. Markdown shortcuts work: `# `, `## `, `- `, `1. `, `> `, `[] ` and `---`.
- A mood and tags for each entry, autosave, and a focus mode.
- A journal page with search, mood and time-of-day filters, and a 16-week mood calendar.
- Google Drive sync, Markdown export, and JSON backup and restore (pictures included).

## How storage works

The site is **local-first**:

1. Everything is saved in the browser straight away: pages in `localStorage`, pictures in IndexedDB. The journal opens instantly and works offline.
2. When a visitor presses **Connect Google Drive** and signs in, the site creates a folder in their Drive and keeps it in sync:

   ```
   My Drive/
   └── Stillwater Journal/
       ├── Entries/   one .json file per page, e.g. "2026-11-29 A slow Sunday.json"
       └── Images/    one file per picture
   ```

3. Changes upload in the background a moment after you stop typing. The site also pulls changes from other devices when the tab comes back into view, and every 2 minutes.

The site asks only for the `drive.file` permission. That lets it see and change **only the files it created**, never the rest of someone's Drive. Data goes directly from the visitor's browser to Google; nothing passes through your Vercel deployment.

If two devices edit the same page, the most recent save wins. Deleting a page on one device removes it everywhere at the next sync.

## Setup: create a Google OAuth client (once, about 10 minutes)

1. Open <https://console.cloud.google.com/> and create a project (for example, "Stillwater Journal").
2. Go to **APIs & Services → Library**, search for **Google Drive API**, and click **Enable**.
3. Go to **Google Auth Platform** (called **OAuth consent screen** in some consoles):
   - **Branding:** app name "Stillwater Journal", your support email, and the developer contact email.
   - **Audience:** user type **External**.
   - **Data access:** add the scope `https://www.googleapis.com/auth/drive.file`.
4. Go to **Clients → Create client**:
   - **Application type:** Web application.
   - **Authorized JavaScript origins:** add `https://YOUR-APP.vercel.app` (and any custom domain), plus `http://localhost:8765` for local testing.
   - You don't need any redirect URIs.
5. Copy the **Client ID** (it ends in `.apps.googleusercontent.com`) into the meta tag near the top of `index.html`:

   ```html
   <meta name="google-client-id" content="1234567890-abc123.apps.googleusercontent.com">
   ```

   The client ID is not a secret, so committing it to GitHub is fine.

6. **Testing vs. production.** A new app starts in *Testing* mode. Only Google accounts you add under **Audience → Test users** can sign in, and their access lasts 7 days. When you're ready, press **Publish app**. `drive.file` is a non-sensitive scope, so Google doesn't require a security review for it. Until your branding is verified, visitors may see an "unverified app" notice.

With the meta tag left empty, the Drive button is hidden and the site works with browser storage only.

## Run locally

It's a single static file with no build step.

```bash
python -m http.server 8765
# open http://localhost:8765
```

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repo.
3. Set the framework preset to **Other**. Leave the build command empty and set the output directory to the repo root (or to this folder if it sits inside a larger repo).
4. Deploy, then add the Vercel URL to **Authorized JavaScript origins** in your Google client (step 4 above).

## Known limits

- **Signing in again:** Google gives browser-only apps a sign-in that lasts about an hour. After that, the Drive button shows **Reconnect Drive**, and one click picks up where it left off. Writing never stops in the meantime, because changes queue in the browser and upload after reconnecting. Staying signed in for weeks would need a small server (for example a Vercel function) to hold a refresh token.
- **Pop-ups:** Google's sign-in opens in a pop-up, so pop-ups must be allowed for the site.
- **Pictures:** pictures are resized to at most 1800 px before saving. Deleting a page doesn't delete its pictures from Drive.
