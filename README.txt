PRIMEBOOK X — FULLSCREEN EDITION (PWA)

WHAT THIS DOES
This package makes PRIMEBOOK X installable as a web app. Once installed from a secure HTTPS
website, supported browsers can launch it in a dedicated fullscreen window without Chrome's
normal address bar or tab strip. If fullscreen display is unavailable, the browser may use
standalone mode instead.

IMPORTANT LIMIT
This is still an app running on top of PrimeOS. It does NOT replace the PrimeOS desktop,
taskbar, system settings, Wi-Fi controls, or Android launcher.

WHY YOU CANNOT INSTALL IT DIRECTLY FROM THE ZIP
PWA installation requires the files to be served from HTTPS (or localhost). Opening index.html
straight from the extracted ZIP/file manager is fine for previewing, but it will not enable
PWA installation or offline service-worker support.

PUBLISH IT USING GITHUB PAGES
1. On your Primebook, extract this ZIP.
2. Open the GitHub website and sign in.
3. Create a new repository named: primebook-x
4. Set it to Public, then create the repository.
5. Open the new repository and choose Add file > Upload files.
6. Upload the CONTENTS of the folder named Primebook_Tahoe_Desktop_PWA:
   - index.html
   - manifest.webmanifest
   - service-worker.js
   - the entire icons folder
   Also upload README.txt if you like.
7. Commit the uploaded files to the main branch.
8. Open the repository's Settings > Pages.
9. Under Build and deployment, choose Deploy from a branch.
10. Choose branch main and folder /(root), then Save.
11. Open the published Pages address shown on that screen in Chrome on your Primebook.

INSTALL ON PRIMEBOOK
12. In Chrome, open the published address.
13. Open Chrome's three-dot menu. Choose Install app if it appears.
    If Chrome shows Add to Home screen instead, choose that.
14. Confirm the install.
15. Launch PRIMEBOOK X from the PrimeOS app list/home screen.
16. Use the desktop's Control Centre or Settings window to switch appearance and wallpaper.

TROUBLESHOOTING
- If Install app is missing, make sure the URL starts with https:// and that all files were
  uploaded to the repository's root (not inside an extra nested folder).
- Refresh the page after the Pages site is published.
- If the installed app still shows browser controls, that browser/PrimeOS build may not honour
  fullscreen display mode; it may fall back to standalone mode.
- To update later, upload the new files to the same repository and refresh/reopen the app.

SAFETY
No rooting, APK sideloading, firmware flashing, or system permission changes are required.
