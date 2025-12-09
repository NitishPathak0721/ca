# Student Portfolio — Multi-page (HTML + CSS)

This folder `portfolio/` contains a multi-page student portfolio built with only HTML and basic CSS. It satisfies the assignment requirements: semantic HTML, CSS styling, use of float and Flexbox, HTML form, and proper folder structure.

Structure:

- `portfolio/index.html` — Home page
- `portfolio/about.html` — About Me page (uses `float` for profile image)
- `portfolio/skills.html` — Skills & Projects page (uses Flexbox for cards)
- `portfolio/contact.html` — Contact form page
- `portfolio/css/styles.css` — shared stylesheet
- `portfolio/images/profile.svg` — placeholder profile image

How to preview locally:

Option A — Open file directly
- Double-click `portfolio/index.html` in the file explorer and open it in a browser.

Option B — Run a local static server (recommended so relative links and fetches behave like on a real host):

```cmd
cd "c:\Users\Nitish\Desktop\wdww\portfolio"
python -m http.server 8001
# open http://localhost:8001 in your browser
```

GitHub Pages (publish steps):

1. Create a new GitHub repository (or use an existing one).
2. Copy the contents of the `portfolio/` folder into the repository root (or a `docs/` folder).
3. Commit & push to GitHub.
4. In the repository settings, enable GitHub Pages and point the source to the repository root or `docs/` branch.
5. After a minute, your site will be published and available at `https://<your-username>.github.io/<repo-name>/` (or the repository root URL).

Notes & next improvements:
- Add real images and project pages for each project card.
- Hook the contact form to a server endpoint or services like Formspree to receive messages.
- Add accessibility checks and more responsive tweaks.
