# Ibrahim Saoudi - Portfolio

Plain HTML, CSS and JavaScript. No build step. Fonts load from Google Fonts, with system fonts as fallback.

## Mini projects
`projects/` holds four small apps (GPA calculator, weather, task list, quiz) that share `app.css` and `app.js`.
Their cards are in `js/data.js`. The weather app needs internet and uses Open-Meteo (free for non-commercial use, keep the attribution link).

## Images
The gallery photos and project screenshots are included.
To use your own avatar, copy `assets/images/profile/me.svg` from your old project (or add a photo and change the name in `index.html`).
Without it, the About section shows the logo.

## Run
Open the folder in VS Code and use "Open with Live Server", or open `index.html` in a browser.

## Edit
- Skills, projects, posts, gallery and social links: `js/data.js`
- Without a form server, the contact form offers to open the message as a Telegram draft (and by email if set)
- All text (English and Arabic): `js/i18n.js`. The CV uses the same text.
- Email and form: `CONFIG` at the top of `js/script.js`. Without `formEndpoint` the form tells the visitor the message was not sent.
- Colours: top of `css/style.css`

## Blog
The Blog section and its menu link stay hidden until at least one post in `js/data.js` has a `url`.

## Publish on GitHub Pages
Put these files at the root of the repository, then Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
