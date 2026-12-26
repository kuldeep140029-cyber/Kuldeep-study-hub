KULDEEP STUDY HUB — WEBSITE PUBLISHING FILES

FILES
- index.html: the website homepage. Keep this exact filename.

PUBLISH WITH GITHUB PAGES (FREE)
1. Sign in to https://github.com/ and create a new public repository, for example: kuldeep-study-hub.
2. Upload index.html from this folder to the top/root of the repository (not inside another folder).
3. Open the repository's Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select the main branch and /(root), then Save.
6. Wait for the published URL shown in Settings → Pages. It will usually look like:
   https://YOUR-USERNAME.github.io/kuldeep-study-hub/

ALTERNATIVE: NETLIFY DROP
1. Open https://app.netlify.com/drop
2. Drag and drop the entire kuldeep-study-hub folder.
3. Netlify will provide a public website URL.

IMPORTANT NOTES
- This is a static HTML website; no build command or server is needed for the basic site.
- An internet connection is needed for the external Google Fonts, chess.js and Three.js libraries, and outbound links.
- The AI answer box currently depends on a Claude-hosted integration that is not included in this static package. On ordinary static hosting it will show its fallback message; the Google and ChatGPT links remain available. Do not put private API keys in this HTML file. A real AI backend should be added separately using a secure serverless function.
- Study time, settings and quiz history are stored in each visitor's own browser, not in a shared account.
