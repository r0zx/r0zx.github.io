# Yatin Dhiman · r0zx

Source for [r0zx.github.io](https://r0zx.github.io), a portfolio and writing site about application security, Python security tooling, and web vulnerability testing.

## Site content

- **Home** — featured projects and recent writing
- **Projects** — MWAVS and Sec-Utils
- **CTF Walkthroughs** — selected writeups from training labs
- **About** — focus areas and contact links
- **Writing** — project notes and testing writeups

## Local development

This site uses Jekyll and the Chirpy theme. With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

The site is deployed to GitHub Pages through the workflow in `.github/workflows/`.

## Publishing a writeup

Keep unfinished work in `_drafts/`. Before publishing, follow the [post publishing checklist](docs/post-publishing-checklist.md), then move the finished post into `_posts/` and add CTF writeups to the CTF index.
