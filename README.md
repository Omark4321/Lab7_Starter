# Lab 7 - Omar

**Q1:** I'd go with (a), a GitHub Action that runs on push. Doing it manually before pushing works in theory but people forget, and waiting until after all development defeats the point of catching bugs early. Having CI run the tests automatically means broken code can't quietly sneak into main, and you don't have to rely on anyone remembering to do it.

**Q2:** No. End-to-end tests are slow and they spin up a whole browser just to check if some function gave back the right number, which is overkill. A regular unit test would do the same job way faster and with less setup.

**Q3:** Navigation mode runs a full page load and audits stuff like performance, accessibility, SEO etc from the perspective of someone visiting the site fresh. Snapshot mode just looks at the page in its current state without reloading, so it's good for testing things after the user has interacted with the page like opening a modal or signing in.

**Q4:** The product images could be compressed or served in webp since they're pretty big right now. The site could also add proper alt text on images and meta description tags for SEO and accessibility. And it could fix contrast issues on some of the text so it's more readable for people with low vision.
