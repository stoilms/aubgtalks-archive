# AUBGTalks — archived website

A preserved copy of **AUBGTalks**, the student project that recorded and published talks by guest speakers at the [American University in Bulgaria](https://www.aubg.edu/).

**Live at [aubgtalks.stoilms.com](https://aubgtalks.stoilms.com)**

The project ran from 2012 to 2020 at `aubg.edu/talks`, and earlier at `aubg.bg/talks`. It is no longer active. This repository holds the site as it existed when it stopped — 86 recorded talks across economics, politics, history, journalism, computer science and science, plus the pages describing the project and the people who ran it.

## What this repository is

Static HTML, served by GitHub Pages. There is no build step in CI, no framework and no dependencies — what is committed here is exactly what is served.

The original was a WordPress site. Rather than port the content to a modern static site generator, which would have meant rebuilding the theme and losing the original design, its rendered pages were crawled into flat HTML. The archive therefore looks and behaves as the site did, down to the layout and typography of its 2013 theme.

The HTML here is now the master copy, and all changes are made to it directly. The WordPress install is kept offline as a backup only. **Do not re-crawl it over this repository:** that would remove PostHog from every page and undo the sitemap, canonical and `noindex` fixes.

URLs are preserved from the original site, so links and citations from that era still resolve.

## What has changed from the original

- An archive notice appears at the top of every page, explaining that the site is no longer maintained.
- Comment submission and search were removed. They required a server; existing comments remain as static text.
- Google Analytics was removed. The archive uses [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/) and [PostHog](https://posthog.com/) in cookieless mode, neither of which stores anything in the visitor's browser or builds personal profiles — so there is no consent banner. The PostHog settings live in `wp-content/analytics/posthog.js`, which every page loads.
- A defunct Google Plus script was removed, and resources that loaded over plain HTTP were switched to HTTPS.
- Self-referencing links point at the current domain.
- `sitemap.xml` lists only pages that exist and are indexable, with each talk's last-modified date. Every page carries a single absolute, self-referencing canonical tag, and the topic, lecture-series and course category pages are indexable; tag, date and pagination archives remain `noindex`.

Content, design, layout and images are otherwise untouched. Some outbound links have inevitably rotted in the years since; the archive notice says so.

## Making changes

Edit the HTML, commit, and push to `main`. GitHub Pages publishes it within a few minutes. To preview locally, run `python3 -m http.server` in the repository root and open `http://localhost:8000`.

- **One talk appears in many files.** Its title, excerpt or thumbnail can also be in the homepage slider, category, tag and date listings, other talks' links and the `feed/` files. Search the whole repository for the talk's URL slug, for example `git grep -l alexander-chernev-lifestyle-branding`, and update every copy that needs it.
- **Menus, the archive notice, the footer and the analytics snippets are repeated in every page.** Change them with a scripted find-and-replace, then check that the number of files changed is what you expect.
- **Styling is shared.** It lives in `wp-content/themes/videozoom/style.css` and `custom.css`.
- **If you add, remove or rename a page,** update `sitemap.xml` and give the page one absolute canonical tag pointing at itself. If you change a talk's content, update its `<lastmod>` in the sitemap.
- **Use `https://` for anything a page loads,** or browsers will block it.
- **Do not delete `CNAME` or `.nojekyll`.** The first sets the custom domain. The second stops GitHub running the site through Jekyll, which drops files whose names start with an underscore.
- **Everything committed here is public and stays in the git history,** so check for email addresses and secrets first.

## Contributing

This is a historical archive rather than a living site, so pull requests adding or changing content are not expected. If you spot something genuinely broken — a missing image, a page that fails to load — an issue is welcome.

## Credits

AUBGTalks was created and run by students and staff of the American University in Bulgaria. The recordings remain on the [AUBGTalks YouTube channel](https://www.youtube.com/AUBGTalks), which is where the videos embedded here are served from.

Archived and maintained by [Stoil M. Stoilov](https://github.com/stoilms), founder of AUBGTalks.
