# PIXELPLAY — Free Web Arcade

A static, responsive game portal built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser. For best results, use VS Code with the Live Server extension.

## Deploy to GitHub Pages
1. Sign in to GitHub and create a **new public repository** (for example, `pixelplay`).
2. Extract this ZIP on your computer.
3. Upload `index.html` and this `README.md` to the repository's **root** (not inside an extra nested folder), then commit the changes.
   - Or use Git:
     ```bash
     git init
     git add .
     git commit -m "Deploy PIXELPLAY"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/pixelplay.git
     git push -u origin main
     ```
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main**, folder **/(root)**, then click **Save**.
7. Wait for the Pages deployment to finish. Your site will be available at:
   `https://YOUR-USERNAME.github.io/pixelplay/`
   (If your repository is named `YOUR-USERNAME.github.io`, the URL is `https://YOUR-USERNAME.github.io/`.)

## Important notes
- GitHub Pages is static hosting. This project stores custom games and the Whop checkout URL in the visitor's browser via `localStorage`. Admin additions are therefore local to that browser/device and do not automatically publish to every visitor.
- The admin code is present in front-end JavaScript, so it is **not secure authentication**. Anyone who inspects the page source can discover it. Do not use this as a production admin system or store secrets in it.
- Whop support buttons open the URL configured in the Admin Studio. Add your own valid Whop checkout/donation URL.
- Some third-party games block iframe embedding. Use **Open in New Tab** for those games.
- Fonts, Lucide icons and remote thumbnail images load from external services, so an internet connection is required for those resources.
- Built-in games are simple browser mini-games. They are not copies of third-party games.
