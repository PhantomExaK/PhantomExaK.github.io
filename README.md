# Project Portal

My personal web portfolio: one place for my work in **art & design**, **programming / web** and **video games**.

Started as a class project at Atlantic University (Bachelor's in Programming) and will become my job-hunting portfolio.

**Live site:** https://phantomexak.github.io/ *(coming soon)*

---

## Sections

| Section | What's in it |
|---|---|
| Art & Design | Illustration, comics, graphic design |
| Programming / Web | Websites and code projects (e.g. Foamy-Brew) |
| Video Games | Game projects, GDDs, gameplay clips (e.g. Project Gunk, The Keeper) |
| About / Contact | Bio, resume, links |

## Tech stack

- **HTML**: content and structure
- **CSS**: layout and styling
- **JavaScript**: interactive features, added gradually
- No frameworks and no build step. The files in this repo are exactly what gets served.

## Project structure

```
PhantomExaK.github.io/
├── index.html      # home page
├── 404.html        # "page not found" page
├── .nojekyll       # tells GitHub Pages to serve files as-is
├── css/            # stylesheets
├── js/             # scripts
├── assets/         # images, clips, logo
├── art/            # Art & Design section
├── programming/    # Programming / Web section
├── games/          # Video Games section
└── about/          # About / Contact section
```

*(Folders are added as each section is built.)*

## Run it locally

1. Clone the repo:
   ```
   gh repo clone PhantomExaK/PhantomExaK.github.io
   cd PhantomExaK.github.io
   ```
2. Start a local server in the project folder:
   ```
   python -m http.server
   ```
3. Open http://localhost:8000 in a browser.

## Deployment

- **Current host:** GitHub Pages. Every push to `main` updates the live site.
- **Planned:** move to Netlify once the site is about halfway built, for preview links, contact forms and redirects.

## Development

- **Machine:** ASUS ROG Zephyrus G14 (EndeavourOS)
- **Editor:** VSCodium
- **Version control:** Git + GitHub CLI

## Status

- [x] Repo created
- [ ] Home page + navigation to all sections
- [ ] Project cards and detail pages
- [ ] Section content (art, programming, games)
- [ ] Visual design and branding
- [ ] Move to Netlify

## Author

**PhantomExaK**: designed and built by me, documented with help from Claude (Anthropic).
