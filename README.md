# dirtybirdy

DIRTY BIRDY APP: SETUP (about 10 minutes, free)

WHAT'S IN THIS FOLDER
  index.html            the whole app (stats, leaderboard, badges, bios)
  manifest.webmanifest  app name, colors, icons
  sw.js                 lets the app open fast and work offline
  icons/                the Dirty Birdy app icons
Keep every file and the icons folder together.

PUT IT ONLINE FREE WITH GITHUB PAGES
 1. Make a free account at github.com.
 2. Click + (top right), New repository. Name it dirtybirdy. Set it to Public. Create it.
 3. On the new repo page click "uploading an existing file".
 4. Drag in index.html, manifest.webmanifest, sw.js and the icons folder, plus .nojekyll if your computer shows it. Click Commit changes.
 5. Go to Settings, Pages. Under Branch pick main, folder / (root), Save.
 6. After a minute your app is at:  https://YOURNAME.github.io/dirtybirdy/
 Send that link to the league.
 (Netlify Drop at app.netlify.com/drop also works: drag the whole 
folder onto the page.)

INSTALL ON A PHONE
 iPhone (use Safari): open the link, tap Share, Add to Home Screen, Add.
 Android (use Chrome): open the link, tap the menu, Install app (or Add to Home screen).
It then opens full screen with the Dirty Birdy icon.

UPDATING AFTER EACH EVENT
 Send Claude the new record book (xlsx). Claude sends back a new index.html.
 On GitHub open your repo, click Add file, Upload files, drop in the new index.html, Commit.
 Members get the new numbers the next time they open the app with a connection.