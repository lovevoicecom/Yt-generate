# Yt Generate

A mobile-first YouTube creator studio: one Cloudflare Worker backend, one HTML app, and an Android APK built by GitHub Actions.

## Files

| File | Purpose |
|---|---|
| `yt-generate-worker.js` | Backend (YouTube Data API, Gemini, transcripts) |
| `wrangler.toml` | Worker deployment config |
| `yt-generate.html` | The app (source of truth) |
| `www/index.html` | Identical copy bundled into the APK |
| `package.json` | Capacitor 7 dependencies and scripts |
| `capacitor.config.json` | Android app config |
| `.github/workflows/build-yt-generate-apk.yml` | APK build |

Keep this folder layout in the repository root.

## 1. Get the two API keys

- **YouTube:** Google Cloud Console → create a project → enable **YouTube Data API v3** → Credentials → Create API key. Restrict it to that API.
- **Gemini:** <https://aistudio.google.com/apikey>.

## 2. Deploy the Worker

On a computer (Node 22 or newer for Wrangler), from the project folder:

```bash
npx wrangler@4 login
npx wrangler@4 deploy
npx wrangler@4 secret put YOUTUBE_API_KEY
npx wrangler@4 secret put GEMINI_API_KEY
npx wrangler@4 secret put APP_TOKEN
```

`APP_TOKEN` is optional but recommended. Without it, anyone who learns your Worker URL can use up your quota. Choose a long random string and enter the same one in the app under Settings.

**Phone only:** Cloudflare dashboard → Workers & Pages → create a Worker named `yt-generate-worker` → Edit code → paste `yt-generate-worker.js` → Deploy. Then add the keys under Settings → Variables and Secrets, type **Secret**.

Check it: open `https://yt-generate-worker.<your-subdomain>.workers.dev/health`. Both `youtubeKey` and `geminiKey` should be `true`.

For local development, put the keys in a `.dev.vars` file (never commit it) and run `npm run worker:dev`.

## 3. Connect the app to the Worker

Use either method:

1. **Inside the app:** ⚙ Settings → paste the URL → **Save & test**. It is saved in `localStorage`.
2. **Built-in default:** edit this block in `yt-generate.html`, then run `npm run sync:web`:

```js
const YT_GENERATE_CONFIG = {
  workerUrl: "https://yt-generate-worker.your-subdomain.workers.dev"
};
```

For APK builds you do not need to edit anything. Add a repository variable named `YT_WORKER_URL` (GitHub → Settings → Secrets and variables → Actions → **Variables**) and the workflow writes it into the bundled app.

**Reset to Default** removes the saved override and returns to the built-in URL.

`localStorage` is per origin. The APK, a hosted page and a local file each keep their own settings and channels.

## 4. Build the APK

1. Push the files to the `main` branch of a GitHub repository.
2. Add the `YT_WORKER_URL` variable (optional, see above).
3. Actions → **Build Yt Generate APK** → **Run workflow**.
4. When it finishes, download the `yt-generate-debug-apk` artifact. GitHub wraps artifacts in a zip; extract `app-debug.apk` and install it (allow "Install unknown apps").

The workflow copies `yt-generate.html` over `www/index.html` on every run, so edit only `yt-generate.html`.

If the repository has no `package-lock.json`, the workflow creates one before `npm ci`. For reproducible builds, run `npm install` once locally and commit the lockfile.

### Keeping your data across updates

A new APK installs over the old one only if both are signed with the same key. The workflow caches the debug keystore, but GitHub deletes caches that go unused. For a permanent key:

```bash
keytool -genkeypair -v -keystore debug.keystore -storepass android -keypass android \
  -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
base64 -w0 debug.keystore
```

Save the output as the repository secret `DEBUG_KEYSTORE_BASE64`. Do not commit the keystore. A debug APK is for your own use, not for the Play Store.

## 5. Bundled app or live URL

**Bundled (default).** `capacitor.config.json` has `"webDir": "www"` and no `server.url`. The screens ship inside the APK; app updates need a new build.

**Live HTTPS URL.** Host `yt-generate.html` (for example on Cloudflare Pages) and change the `server` block:

```json
"server": {
  "androidScheme": "https",
  "url": "https://your-site.pages.dev/yt-generate.html",
  "cleartext": false
}
```

Rebuild once. After that, updating the hosted page updates the app. Note:

- The app then needs the hosted page to load at all.
- The `YT_WORKER_URL` injection applies to the bundled copy only, so set `workerUrl` in the hosted file or use Settings.
- Capacitor documents `server.url` mainly as a development option. Prefer bundled for anything you distribute.

To lock CORS down, set `ALLOWED_ORIGINS` in `wrangler.toml`, for example `"https://localhost,https://your-site.pages.dev"`, and redeploy. `https://localhost` is the APK. CORS limits browsers only; `APP_TOKEN` is what blocks other callers.

## Using the app

- **Channels:** four starter names are included with no handles. Tap **Edit**, add the @handle or Channel ID, then **Sync**.
- **Create:** enter a topic and Generate. A selected channel with a handle is synced automatically if its data is older than 24 hours.
- **Transcript:** YouTube captions first, then Gemini transcription (if ticked), then manual paste.
- **Inspect:** full channel details, plus **Save to my channels**.
- **Live:** polls every 15, 30 or 60 seconds, pauses when the app is in the background and on quota errors.

## Limits to know

- **Transcripts:** YouTube often blocks caption requests from server IPs, including Cloudflare's. The method it uses is unofficial and can break. Gemini transcription works on public videos only, can misread words, and may cut off long videos. Manual paste always works.
- **YouTube quota:** by default 10,000 units a day, plus a separate 100 calls a day for search. A channel inspect or sync uses one search call. A live check uses 1–3 units.
- **Subscriber counts** are rounded to three significant figures by YouTube.
- **Gemini models:** the Worker tries `gemini-3.8-flash`, `gemini-3.6-flash`, then `gemini-3.5-flash-lite`. Set `GEMINI_MODEL` in `wrangler.toml` to prefer another. Check current pricing and free limits in AI Studio.
- **Scores** are a checklist (length, keywords, structure), not a prediction of views.
- **Offline template:** if Gemini fails, you get a basic template with a clear warning.
- **Disclaimer:** a footer does not grant permission to use someone else's material.
- **Capacitor 7** is used because this build targets Node 20, but its extended support ended on 8 December 2026. To move to Capacitor 8, use Node 22 in the workflow and update the three `@capacitor` packages.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Cannot reach the Worker" | Check the URL, and `ALLOWED_ORIGINS` if you changed it |
| "Access token is missing or wrong" | Enter the same value as the `APP_TOKEN` secret |
| `YOUTUBE_ERROR` mentioning referrer or IP | Remove website/IP restrictions from the key; keep only the API restriction |
| Gemini quota error | Wait, or check limits in AI Studio |
| "App not installed" on update | Signing key changed: uninstall the old app (this erases saved channels) |
