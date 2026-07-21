# Partner Request → Review Doc

### 👉 [Try it now](https://jchuang3.github.io/partner-marketing-request-tool/)

No install, no login required for basic use. Just click and go.

---

## What this does

Turns a messy Slack request into a clean, formatted review doc in under a minute.

If you've ever had to take a partner's "can you repost our tweet?" message and
manually retype it into your team's review template — DRI, TL;DR, approval
table and all — this does that part for you.

**Before:** copy from Slack → reformat by hand → paste into a doc → fix the
layout → repeat every single time.

**After:** paste the content in → the doc is already built → copy it over or
have the tool create the Google Doc for you.

## How to use it

1. Open the tool ([link above](https://jchuang3.github.io/partner-marketing-request-tool/))
2. Pick the request type: **Co-marketing (repost)** or **Content review only**
3. Paste in the partner's content — plain text, an X post, or a Google Doc link
4. Your name and the default channel are remembered after the first time, so
   you won't have to retype them
5. The right side shows your finished doc, laid out and ready
6. Click **Copy for Google Docs** to paste it straight into your doc, or
   **Create Google Doc** to have it made for you automatically

That's it — what used to take retyping and reformatting now takes one paste.

## A couple of things worth knowing

- Everything runs in your browser. Nothing is stored anywhere except your name
  and default channel, which are saved locally so you don't have to retype them.
- The **Create Google Doc** and **fetch an existing doc's text** buttons need a
  one-time Google sign-in setup — see `SETUP_GOOGLE_OAUTH.md` if you want that.
  Without it, everything else still works.
- If you try the Google Docs buttons, you'll see a **"Google hasn't verified
  this app"** screen. That's expected — this is a small personal tool, not a
  published product, so Google hasn't reviewed it. It's safe for the people
  it's meant for; click **Advanced → Go to (site) (unsafe)** to continue. Only
  a short list of approved accounts can get past this at all — everyone else
  is blocked outright. Either way, the core tool (paste content, get a
  formatted doc, copy it) works with no Google sign-in and no warning.

---

## For reference: hosting this yourself

This section is for anyone setting up their own copy of the tool — not needed
just to use it.

On your computer, from this folder:

```bash
git init
git add index.html README.md
git commit -m "Partner request → review doc tool"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

(Create the empty repo on github.com first.)

Then turn on **GitHub Pages** for the repo (Settings → Pages → deploy from
`main` branch, root folder) to get your own live link like the one at the top
of this page.

### Notes / things you might want to adjust
- The DARCI approval table rows are hardcoded near the top of the JS in
  `index.html` — easy to edit if your reviewer list ever changes.
- "Content review only" skips the approval table entirely, since that heavier
  template doesn't apply there — it just gives a clean DRI / TL;DR / content
  summary.
- No Slack integration on purpose — pulling messages straight out of Slack
  would need a company-approved Slack app/bot. This tool handles the actual
  bottleneck (reformatting into the doc); you still paste the source content in.
