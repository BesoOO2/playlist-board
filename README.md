# Playlist Board — proof of concept

A kanban board for sorting your YouTube music into playlists, then syncing the result back to YouTube.

## Start it

1. Unzip the folder somewhere permanent (e.g. `Documents\Playlist Board`).
2. Double-click **start.bat**. A small window opens and your browser goes to **http://localhost:8000**.
   - Keep that window open while you use the board. Close it to stop.
   - If Windows warns about the file, click **More info → Run anyway**.
3. Pick **Try demo mode** to play with fake songs, or **Use my YouTube**.

Don't open `index.html` by double-clicking it — Google sign-in only works through `start.bat`.

**If start.bat doesn't work:** if you have Python installed, open a terminal in this folder and run
`python -m http.server 8000`, then go to http://localhost:8000. It must be port **8000**.

Your board is saved in the browser for `http://localhost:8000`. Use **☰ → Export backup** now and then.

## Use it from a link instead (GitHub Pages — no server on the PC)

Good for a work PC: nothing to install or run, you just open a web address.

1. Sign in (or sign up, free) at https://github.com.
2. **+ → New repository** → name it `playlist-board` → **Public** → **Create repository**.
3. Click **uploading an existing file** → drag in **index.html** → **Commit changes**.
4. **Settings → Pages** → Source **Deploy from a branch** → Branch **main**, folder **/ (root)** → **Save**.
   After a minute or two your link appears: `https://YOUR-NAME.github.io/playlist-board/`
5. In Google Cloud → **Google Auth Platform → Clients** → your client →
   **Authorised JavaScript origins → Add URI** → `https://YOUR-NAME.github.io`
   (just that — no `/playlist-board`, no slash at the end) → **Save**. It can take a few minutes to apply.
6. Open your link → **Use my YouTube** → ☰ → Settings → paste the Client ID → Sign in.

Notes:
- The repository is public, so anyone can see the page's code. None of your data is in it — the Client ID and your board live only in your browser.
- Each browser keeps its own board. To move your board between home and work, use **☰ → Export backup** on one and **☰ → Restore from backup** on the other.
- When you get a new version of `index.html`, upload it to the repository again (same name) to replace the old one.

## One-time setup for your real YouTube

**On YouTube**
1. Rename your main music playlist to **Dump**.
2. Create an empty playlist called **Sort**.

**Google Cloud (free)**
1. Go to https://console.cloud.google.com and create a project called **Playlist Board**.
2. Search for **YouTube Data API v3** → **Enable**.
3. Search for **Google Auth Platform** (or "OAuth consent screen") → **Get started**:
   app name *Playlist Board*, your email, audience **External**, your email again, agree, **Create**.
4. **Audience → Test users → Add users** → the Google account that owns your playlists.
5. **Clients → Create client** → type **Web application** →
   under **Authorised JavaScript origins** add `http://localhost:8000` → **Create**.
6. Copy the **Client ID** (ends in `.apps.googleusercontent.com`).

**In the board**
1. ☰ → **Settings** → paste the Client ID → **Sign in with Google**.
   Google will say the app isn't verified — that's expected for your own project. Click **Continue**.
   If your channel is a Brand Account, pick that channel.
2. Click **Load my playlists**, choose **Dump** and **Sort**, **Save**.
3. Press **Scan**. Then **+ Column** to add the playlists you sort into.

Sign-in lasts about an hour; click **Sign in with Google** again when asked.
While the Google project is in "Testing" status, Google asks you to approve it again every 7 days.

## How it works

- **Main** = every song that isn't in a sorted playlist yet. It only exists in the tool.
- **Maybe** = songs you can't decide on. Also tool-only.
- Other columns = real YouTube playlists.
- Nothing changes on YouTube until you press **Sync** and confirm the review list.
- YouTube allows about 10,000 units a day; adding or removing one song costs 50.
  When the allowance runs out, Sync stops. Press Sync again after the reset (shown at the top) and it carries on.
- **Scan** reads YouTube, marks dead videos, pulls new songs from Sort, and lists anything changed on YouTube outside the tool for you to decide.

Press **☰ → Keyboard and markers** for shortcuts.
