MY ATTENDANCE DASHBOARD — CONNECTED PWA

This package has the requested settings already applied:

1. API_URL is set to:
https://script.google.com/macros/s/AKfycbwLe9gZ4UlmiUjxJTbgaPOlcI3nNT2aouL54163AOvRpiIyKfrQ0eLyr5M223Pqax9J9Q/exec

2. Service worker cache name is:
attendance-dashboard-v3

Files to publish to the ROOT of your GitHub Pages repository:
- index.html
- manifest.webmanifest
- sw.js
- icon.svg

Steps:
1. Extract this ZIP on your computer.
2. Open your GitHub Pages repository.
3. Upload/replace the four website files listed above in the repository root.
4. Wait for GitHub Pages to publish.
5. Open the HTTPS website in Chrome.
6. Tap "Refresh from Google Sheet" to test.
7. The page also refreshes every five minutes while it is open.

If the installed PWA still shows old content, close it fully, reopen it, and refresh. If necessary, remove the old home-screen installation and install it again from the updated website.

IMPORTANT:
- This PWA reads attendance data through your deployed Apps Script URL.
- The endpoint is publicly readable to anyone who obtains its URL. Keep the spreadsheet limited to attendance information; do not store passwords, OTPs or sensitive personal data.
- ChatGPT does not automatically write to the Sheet. When you provide new attendance details here, update the Sheet rows; the PWA will fetch the new values on refresh.
