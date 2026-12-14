Barry Law Interactive Faculty Handbook: installable web app
============================================================

What this is
  A web app faculty can install on a phone, tablet or laptop. It covers the
  2026-2027 Faculty Handbook and the Adjunct Faculty Addendum. Once opened
  once, it works with no internet connection.

How to put it online
  Upload everything in this folder (index.html, manifest.webmanifest, sw.js,
  announcements.json and the icons, guide and push folders) to any web address that uses https, keeping the
  folder layout as it is. For example, a page on the law school website,
  GitHub Pages or Netlify. Nothing needs to be set up on the server.
  Give it its own folder (for example /faculty-handbook/), separate from the
  student handbook, so each app installs on its own.

How faculty install it
  iPhone/iPad (Safari): open the link, tap Share, then "Add to Home Screen".
  Android (Chrome): open the link and tap "Install" on the bar at the bottom
    of the page (or use the menu, then "Install app").
  Windows/Mac (Chrome or Edge): click the install icon in the address bar,
    or the "Install" button at the bottom of the page.

Updating it later
  1. Replace index.html with the new version.
  2. Open sw.js and change VERSION (for example to faculty-handbook-2026-27-v2).
     Keep the "faculty-handbook-" start of the name.
  Installed copies pick up the change the next time someone opens the app
  while online.

Data
  Checklists, the make-up class log and the funds tracker are saved only on
  the device. Nothing is sent anywhere. The Me tab has backup codes for
  moving data to another device.

Announcements (the banner at the top of the app)
  The app reads announcements.json each time it opens. To post an alert,
  edit that file and add an entry inside the "announcements" list. See
  ALERTS-GUIDE.txt for step-by-step instructions. You don't need to change
  sw.js or index.html for this.

Push notifications (optional, uses a free OneSignal account)
  Turned off until "pushAppId" in announcements.json is filled in. The file
  push/onesignal/OneSignalSDKWorker.js must stay at that exact address.
  See ALERTS-GUIDE.txt.
