# nathanpeter.me

Personal portfolio site for Nathan Peter 

**Live site:** [nathanpeter.me](https://nathanpeter.me)

---

## Stack

Plain HTML + CSS + a few lines of vanilla JS. No build step, no dependencies.
Hosted on GitHub Pages with a custom domain (`CNAME`).

## Features

- Light/dark theme (follows system preference, remembers your choice)
- Academic-style layout: Research, Experience, Education
- Templates in HTML comments for adding papers, a headshot, CV and Scholar links

## Run locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## File structure

```
.
├── index.html     # The whole site (styles + script inline)
├── images/        # Logos and (optionally) headshot / paper figures
├── favicon.svg
└── CNAME          # Custom domain for GitHub Pages
```
