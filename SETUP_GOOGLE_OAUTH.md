# Setting up Google Docs integration

This lets the tool pull a Google Doc's text straight in when you paste its
link, and lets it create a brand-new Google Doc pre-filled with the
generated review content. It needs a Google Cloud OAuth client that only
you control — nobody else can use it, and it never touches anything except
docs you explicitly click a button for.

Budget about 15 minutes the first time. You only do this once.

## 1. Create a Google Cloud project
1. Go to https://console.cloud.google.com/
2. Top left, click the project dropdown → **New Project**
3. Name it anything (e.g. "partner-request-tool") → **Create**
4. Make sure it's selected in the project dropdown before continuing

## 2. Enable the Google Docs API
1. Left sidebar → **APIs & Services → Library**
2. Search **"Google Docs API"** → open it → **Enable**

## 3. Configure the OAuth consent screen
1. Left sidebar → **APIs & Services → OAuth consent screen**
2. User type: **External** → Create
3. Fill in app name (anything), your email as support email and developer
   contact → Save and continue
4. **Scopes** step → Add or remove scopes → search for `Google Docs API`
   → check the scope ending `.../auth/documents` (full access — the tool
   needs this to both read existing docs and create new ones) → Update →
   Save and continue
5. **Test users** step → **+ Add users** → add your own Google account email
   (the one you'll actually use to open docs — likely your work Google
   account) → Save and continue
6. Leave publishing status as **Testing**. You do not need to submit this
   for Google's verification — it's just for you, added as a test user.

## 4. Create the OAuth client ID
1. Left sidebar → **APIs & Services → Credentials**
2. **+ Create Credentials → OAuth client ID**
3. Application type: **Web application**
4. Name it anything
5. Under **Authorized JavaScript origins**, add the URL(s) this tool will be
   hosted at — see step 5 below for what that URL is. You can come back and
   add this after step 5 if you don't have it yet.
6. Leave "Authorized redirect URIs" empty — not needed for this flow.
7. **Create**. Copy the **Client ID** shown (ends in
   `.apps.googleusercontent.com`).

## 5. Host the tool on GitHub Pages
OAuth requires a real https:// URL — it won't work opening `index.html`
directly as a local file.

1. Push this repo to GitHub (see README.md for the git commands)
2. On GitHub: repo → **Settings → Pages**
3. Under "Build and deployment", Source: **Deploy from a branch**, Branch:
   **main**, folder: **/(root)** → **Save**
4. GitHub gives you a URL like `https://<your-username>.github.io/<repo-name>/`
   — that's what you'll open the tool at from now on, both at home and at
   work.
5. Go back to your OAuth client (step 4) and add
   `https://<your-username>.github.io` (just the origin, no path) to
   **Authorized JavaScript origins**. Save.

## 6. Wire the client ID into the tool
1. Open `index.html` in a text editor
2. Find this line near the top of the `<script>` section:
   ```js
   const CLIENT_ID = 'YOUR_CLIENT_ID_HERE.apps.googleusercontent.com';
   ```
3. Replace the placeholder with the client ID you copied in step 4
4. Commit and push the change

## 7. Test it
1. Open your GitHub Pages URL
2. Paste a Google Doc link (one you have view access to) into the
   "Partner content" field
3. A **Fetch content from this Google Doc** button appears — click it
4. First time, Google will show a consent screen ("This app isn't
   verified…" is expected for a Testing-mode app — click **Advanced →
   Go to (your app name)** and approve)
5. The doc's text should drop into the content field
6. Separately, fill in the form and click **Create Google Doc** — it
   should create a brand-new doc with the content filled in and give you
   a link to open it

## Notes
- Because this stays in **Testing** publishing status, only the test users
  you added in step 3 can sign in — which is exactly what you want for a
  personal tool.
- If your work Google Workspace account is managed by your company's IT/admins,
  it's possible third-party OAuth apps are restricted org-wide. If sign-in
  fails specifically on your work account but works on a personal Google
  account, that's likely what's happening — worth a quick check with IT
  before assuming the setup is broken.
- Nothing about this sends your data anywhere except directly between your
  browser and Google's API — there's no server in between.
