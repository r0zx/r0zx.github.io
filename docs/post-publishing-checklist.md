# Post publishing checklist

Use this before moving a writeup from `_drafts` into `_posts`.

## Accuracy and scope

- [ ] The target is a CTF or a system you own or have explicit permission to test.
- [ ] Session-specific target and callback addresses are replaced with `<TARGET_IP>` and `<ATTACKER_IP>`.
- [ ] The steps, commands, tool output, and conclusions match what happened in the lab.
- [ ] Anything unverified is marked as a TODO in the draft rather than filled with a guess.
- [ ] No personal credentials, API keys, tokens, or private data are included.
- [ ] Challenge credentials are clearly identified as lab-only; flag values are omitted.

## Readability

- [ ] The opening says what the challenge covers and what the main lesson is.
- [ ] Headings follow the actual flow: reconnaissance, finding, access, escalation, takeaway.
- [ ] Commands are in fenced code blocks with the correct language where practical.
- [ ] Each command has enough context to understand its purpose and expected result.
- [ ] Typos, duplicated notes, empty blocks, and unexplained screenshots are removed.
- [ ] The ending includes a concise lesson or defensive takeaway.

## Images and metadata

- [ ] The post has a unique local cover under `assets/img/posts/`.
- [ ] The cover is linked through `image.path` and has descriptive `image.alt` text.
- [ ] Image files are stored in the repo; no private Notion attachment URLs are used.
- [ ] Front matter includes a title, date, stable permalink, categories, tags, and description.
- [ ] The permalink is unique and all links to it use the same path.

## Publish and verify

- [ ] Move the finished file from `_drafts/` to `_posts/YYYY-MM-DD-slug.md`.
- [ ] Add the post to the CTF index when it is a walkthrough.
- [ ] Run `git diff --check`.
- [ ] Confirm the existing GitHub Actions build, rendered-page checks, and internal-link checks pass.
- [ ] Confirm the deployed post and its cover image load on the live site.
