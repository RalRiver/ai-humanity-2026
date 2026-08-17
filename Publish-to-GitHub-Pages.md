# Publishing the conference app with GitHub Pages

All of this is done in a web browser. You don't need to install anything.

The nine files that make up the app are in the **`publish`** folder. Those are the only files
to upload — the spreadsheet, setup guides and form document stay private.

## 1. Create a GitHub account

Go to **github.com** and sign up. Free is all you need. Use whichever email suits; the account
name becomes part of your web address, so something like `cashmerechurch` reads better than a
personal nickname.

## 2. Create a repository

1. Click the **+** at the top right → **New repository**
2. **Repository name:** `ai-humanity-2026` (this also becomes part of the address)
3. Leave the description blank, and leave **Public** selected
4. Don't tick "Add a README"
5. Click **Create repository**

> **Public means public.** Anyone can see the files. That's fine here — the app contains only
> information you're publishing anyway. Never upload the planning spreadsheet or the publicity
> contacts, which have people's details in them.

## 3. Upload the app

1. On the new empty repository page, click **uploading an existing file**
2. Open your `publish` folder, select all nine files inside it, and drag them onto the page
   — drag the **files**, not the folder itself, or they'll end up in a subfolder and the
   address won't work
3. Scroll down and click **Commit changes**

## 4. Turn on GitHub Pages

1. Click **Settings** (along the top of the repository)
2. Click **Pages** in the left-hand menu
3. Under **Source**, choose **Deploy from a branch**
4. Branch: **main**, folder: **/ (root)** → **Save**
5. Wait a minute or two, then refresh. The address appears at the top of that page:

   `https://YOUR-USERNAME.github.io/ai-humanity-2026/`

That's the link for the QR code. It's served over https, so "Add to Home Screen" works properly
on both iPhone and Android.

## 5. Updating it later

1. Open the repository, click **Add file** → **Upload files**
2. Drag in the changed file (usually just `index.html`)
3. **Commit changes**

The live site updates within a minute or so, at the same address. Attendees see the new version
next time they open the app — no need to re-share the link or reprint the QR code.

## Notes

- **Filenames are case-sensitive** on GitHub Pages. `Banner.jpg` and `banner.jpg` are different
  files there, even though Windows treats them as the same. Keep the names exactly as they are.
- **A custom address** is possible later — Settings → Pages → Custom domain — if the church wants
  something like `conference.cashmerechurch.org.nz`. That needs a DNS change by whoever manages
  the church's domain.
- **If the page shows a 404**, the most likely cause is that `index.html` ended up inside a
  subfolder. Open the repository and check that `index.html` is listed on the front page, not
  inside a folder.
