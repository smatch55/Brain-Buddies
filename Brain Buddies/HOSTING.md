# Permanent public link (free)

## Option A: GitHub Pages (recommended; free, no expiry)
1. Make a free account at github.com and create a **public** repo, e.g. `brain-buddies`.
2. Click **Add file → Upload files** and drag in every file in this folder. Commit.
3. Go to **Settings → Pages**, set Source to `main` / root, and save.
4. About a minute later the link is `https://<your-username>.github.io/brain-buddies/`. Anyone can open it on a phone or PC, with no Claude account needed.

To update: re-upload the changed files.

## Option B: Netlify Drop
Drag the folder onto app.netlify.com/drop. (Guess: unclaimed drops may expire, so sign in with a free account to keep the site. Check the Netlify page when you do it.)

## Limits of the public version
- No cross-device turn sync: each device is its own game, so pass the phone around.
- Progress lives in that browser. Clearing site data or switching browsers resets it.

## If you want cross-device sync later
You'd need a free backend such as Firebase Realtime Database (free Spark tier) or Supabase (free tier). That means swapping `initSync`/`push` for the backend's listen/write calls. It's about 30 lines; ask Claude.
