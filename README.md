# Little Light Library

> Gentle books for hard feelings and brave little hearts.
> A quiet place to find the right story.

Little Light Library is a cozy, accessible, no-login children's story and
resource website for hard feelings, big changes, and brave little hearts. It
creates emotionally thoughtful children's books and caregiver resources for kids
navigating grief, foster care, separation, disability, anxiety, and major life
changes.

This repository is the **frontend-only public website**.

## How it works

The site is a **static, client-rendered** website — there is no build step and
no backend.

- Each page is an `*.dc.html` file (a Design Component export).
- [`support.js`](support.js) is the runtime that renders them. In the browser it
  loads React and Babel (from the unpkg CDN), re-fetches the current page to read
  its `<x-dc>` template, and resolves shared components referenced with
  `<dc-import>` (for example [`Nav.dc.html`](Nav.dc.html) and
  [`Footer.dc.html`](Footer.dc.html)) by fetching the sibling files.
- [`index.html`](index.html) is the entry point and forwards to
  [`Home.dc.html`](Home.dc.html).

Because the runtime uses `fetch()`, the pages must be served over HTTP — opening
a file directly with `file://` will not render. An internet connection is
required so the runtime can load React and Babel from the CDN.

### Pages

| Page | File |
| --- | --- |
| Home | [`Home.dc.html`](Home.dc.html) |
| Books | [`Books.dc.html`](Books.dc.html) |
| Series | [`Series.dc.html`](Series.dc.html) |
| Resources | [`Resources.dc.html`](Resources.dc.html) |
| For Caregivers | [`Caregivers.dc.html`](Caregivers.dc.html) |
| Accessibility | [`Accessibility.dc.html`](Accessibility.dc.html) |
| About | [`About.dc.html`](About.dc.html) |
| Suggest a Book | [`Suggest.dc.html`](Suggest.dc.html) |

Shared components: [`Nav.dc.html`](Nav.dc.html), [`Footer.dc.html`](Footer.dc.html).
The logo lives in [`assets/lll_logo.png`](assets/lll_logo.png).

## Run it locally

Any static file server works. For example:

```bash
npx serve .
# then open the printed http://localhost:... URL
```

## Deploy

This is a static site, so no framework preset or build command is needed.

- **Build command:** _none_
- **Output directory:** the repository root
- **Install command:** _none_

On Vercel, import the repository (or run `vercel`) and deploy with the framework
preset set to **Other**. The root `index.html` redirects to the Home page.

---

Little Light Library resources are educational and supportive, not a replacement
for professional mental health care.
