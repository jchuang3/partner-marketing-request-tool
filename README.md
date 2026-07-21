# Partner Request → Review Doc

A single-file local tool for turning a partner/teammate Slack request into your
DARCI review-doc format — without retyping it by hand.

## Use it right now (no setup)
Just open `index.html` in any browser (double-click it, or drag it into a browser
window). Nothing installs, nothing calls the internet — it's a plain form +
generator that runs entirely in your browser. Your DRI name and default channel
are remembered locally (in your browser) so you don't have to retype them each
time; nothing else about a given request is saved after you close the tab.

This works fully for plain text and X post content. **Google Docs integration
(pulling in an existing doc's text, and creating a brand-new doc) is a
separate, optional step** — see `SETUP_GOOGLE_OAUTH.md`. Until you set that up,
Google Doc links just get pasted as links (copy the doc's text out manually,
same as before), and the "Create Google Doc" button won't work — everything
else about the tool works with zero setup.

## How it works
1. Pick **Co-marketing (repost)** or **Content review only**.
2. Enter your name once — it's remembered for next time.
3. Paste in the partner/teammate's name and their raw content (plain text, an X
   post, or a Google Doc link — whatever they gave you in Slack).
4. A default TL;DR fills in automatically depending on request type — edit it
   freely.
5. The right panel shows the doc, already laid out in your template, including
   the DARCI approval table for co-marketing requests.
6. Click **Copy for Google Docs** and paste directly into your doc — the table
   comes across as an actual table, not plain text. Or click **Create Google
   Doc** to have the tool make a new doc for you directly (requires the OAuth
   setup below).

## Get it onto your work computer via GitHub

If you've set up Google Docs integration (`SETUP_GOOGLE_OAUTH.md`), the tool
needs to be hosted at a real URL (GitHub Pages) for that feature to work —
in that case, skip straight to hosting it and just visit that URL from any
computer, no cloning needed.

If you're skipping Google Docs integration, plain local files work fine:

On your personal computer, from this folder:

```bash
git init
git add index.html README.md
git commit -m "Partner request → review doc tool"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

(Create the empty repo on github.com first — can be private, since this is
just a form generator with no company data baked into it.)

Then on your work computer:

```bash
git clone https://github.com/<your-username>/<repo-name>.git
```

Open `index.html` from the cloned folder in your work browser. Done — no
install, no IT ticket, no server.

## Notes / things you might want to adjust
- The DARCI approval table rows are hardcoded near the top of the JS — easy
  to edit directly in `index.html` if your reviewer list ever changes. DRI
  name and default channel have no hardcoded default — they're blank until
  you type them once, then remembered locally in your browser after that.
- "Content review only" currently skips the approval table entirely, since you
  mentioned your heavier template doesn't apply there — it just gives you a
  clean DRI / TL;DR / content summary. If content-review requests actually do
  need their own (lighter) signoff table, that's a quick addition — just say
  the word.
- No Slack integration here on purpose — pulling messages straight out of Slack
  channels would need a company-approved Slack app/bot, which is a heavier
  lift than a personal tool can take on. This handles the actual bottleneck
  you described (reformatting into the doc), and you still paste the source
  content in.
