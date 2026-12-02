# Lions Coaches' Playbook

The coaches-only copy of the Lions basketball playbook. New plays get drawn here first so the coaches can look them over. The ones the coaches approve are added to the team's playbook later; nothing here shows up for the team until then.

It's the same code as the team site, with its own name, a "Coaches only: plays under review" banner and a purple accent instead of red, so you can tell the two editors apart at a glance.

**Coaches' link:** https://bball4ever.github.io/Lions-Coaches-Playbook/

**Editor:** https://bball4ever.github.io/Lions-Coaches-Playbook/edit.html

The team's site is separate: https://bball4ever.github.io/Lions-Basketball-Playbook/

The **Share** button on the coaches' view shows the link with a QR code to scan. Only share it with coaches.

## Pages

- `index.html` is the coaches' view: every play under review, grouped by type, view only. With no plays it says "No plays to review yet."
- `edit.html` is the editor where new plays get drawn. It saves in your browser as you go, and opens to a blank play when the playbook is empty.

## Updating plays

### Changing the order

In the editor, drag plays up or down in the list on the left. On a phone, drag a play by its ⋮⋮ grip. The coaches' view shows plays in that order within each type, and the order saves and publishes like any other change. New plays start at the end of the list.

### Auto-publish (recommended)

Auto-publish here needs **its own GitHub key for this repo** (Lions-Coaches-Playbook). The key you made for the team site won't work here, and this editor never sees it: the two editors keep their plays and keys apart in the browser, even though both sites are on bball4ever.github.io.

1. Open the editor and click **Auto-publish…**.
2. Follow the steps there to make a GitHub key that can only change **Lions-Coaches-Playbook** (Contents: Read and write), then paste it and click **Turn on**.
3. Edit as usual. The **Coaches' site** pill at the top shows when your plays have been published. The other coaches see them about a minute or two later without reloading.

The key is saved in that browser only, never on the site. **Turn off auto-publish** removes it. If the key expires, the pill says **Coaches' site: not published**; turn auto-publish off and on again with a new key.

If you edit on two devices, each publishes its own copy. When one device notices the site's plays changed somewhere else, it stops and shows **Coaches' site: has newer plays** instead of overwriting them. Click the pill to choose: **Reload from site**, or **Replace the coaches' site's plays with mine**.

### By hand

1. Open the editor and make your changes. They save in that browser as you go.
2. Click **Export plays.json** to download the file.
3. On GitHub, open this repo, click **Add file > Upload files**, drop in the downloaded `plays.json` (it replaces the old one), and click **Commit changes** on `main`.
4. Wait a minute or two. The **Actions** tab shows the deploy; when it's green the coaches see the new plays.

**Reload from site** in the editor throws away what's saved in that browser and loads the plays on this site again.

## Moving approved plays to the team

When the coaches approve a play, open the **team** editor (https://bball4ever.github.io/Lions-Basketball-Playbook/edit.html) and use its **Add from coaches' playbook** button to copy the play over. Once it's on the team site, delete it here so the review list only holds plays still under review.

## Setting up the site (once)

On GitHub, open this repo's **Settings > Pages**, and under **Build and deployment** set **Source** to **GitHub Actions**. Every push to `main` then deploys the site.

## How it's put together

Plain HTML, CSS and JavaScript with no build step. GitHub Pages serves the files as they are. The layout matches the team site's repo, so changes can be copied between them.

- `js/core.js`: play logic (positions, spot names, readout)
- `js/draw.js`: court and play drawing, and animation frames
- `js/viewer.js`: frame tabs, Back, Next, Play all and Full diagram, used by both pages
- `js/team.js` and `js/editor.js`: each page's own parts (`team.js` runs the coaches' view)
- `js/publish.js`: the editor's auto-publish to this repo
- `sw.js`: keeps a copy for when the wifi is bad, in a cache named `lions-coaches-playbook`. It only reads and cleans up its own caches, never the team site's.
- `.github/workflows/pages.yml`: deploys to GitHub Pages on every push to `main`

Things this site saves in the browser all start with `coaches-` (`coaches-playbook-board-plays`, `coaches-playbook-github-key`, `coaches-playbook-published-base`), so they never mix with the team editor's.

`fonts/` holds Barlow, Big Shoulders Display (SIL Open Font License) and Permanent Marker (Apache License 2.0). `vendor/qrcode.js` is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 by Kazuhiko Arase (MIT License).
