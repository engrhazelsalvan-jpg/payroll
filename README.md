# Talaan — install as an app (iOS & Windows)

This folder is a installable web app (PWA). To get the "Install" prompt on
Windows and "Add to Home Screen" on iOS, it needs to be served over HTTPS from
a real web address — phones and browsers won't offer to install a file opened
straight from disk. The good news: free static hosting takes about a minute.

## Fastest option — Netlify Drop (no account needed)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder (index.html, manifest.json, sw.js, icons/) onto the page
3. Netlify gives you an https:// link — open it on your phone/PC

## Alternative — GitHub Pages (free, keeps a stable URL)
1. Create a new GitHub repo and upload these files
2. Repo Settings → Pages → set source to the main branch
3. GitHub gives you a https://yourname.github.io/reponame/ URL

## Installing once it's hosted

**Windows (Edge or Chrome):**
Open the hosted link → click the install icon (⊕) in the address bar, or use
the "Install app" button that appears in Talaan's header → Talaan opens in
its own window with a taskbar/Start Menu icon, like a native app.

**iOS (Safari only — Chrome on iOS can't install apps):**
Open the hosted link in Safari → tap the Share icon → "Add to Home Screen" →
Add. A Talaan icon appears on your Home Screen and opens full-screen.

## A note on your data
While you're previewing Talaan inside this Claude chat, it saves to your
Claude account's private storage. Once you host it and open the hosted
link/installed app, it switches to saving in that browser's local storage
instead — these are two separate places. Do your day-to-day attendance and
payroll entry in the **installed app** once it's set up, so everything stays
in one place. The "Clear all data" button in Settings only clears whichever
copy you're currently using.
