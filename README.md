# Muse landing page mirror (pre-login)

Mirror of the single unauthenticated landing page at
<https://muse.ai/> for GitHub Pages.

- **Fetched at (UTC): `2026-12-20T13:05:01Z`**
- Compact timestamp: `20261220T130501Z`
- Source URL: https://muse.ai/
- Final URL after redirects: https://muse.ai/
- HTTP status: `200`
- Page title: Muse — Your Personal AI Agent from Meta
- Fetched HTML size: 89,399 bytes
- Scope: **pre-login / unauthenticated only.** No login was attempted,
  no account was created, and no login form was submitted.

The exact fetch timestamp is also recorded in `MIRROR_TIMESTAMP.txt`,
in `mirror-meta.json`, as an HTML comment at the top of `index.html`,
and in the first commit message.

## How this mirror was made

The page and its page-requisite assets were fetched once, without
cookies or credentials, with a curl request at the timestamp above.
Assets referenced by the page were then downloaded from `muse.ai`
(85 files, no failures): Next.js CSS/JS chunks under
`_next/static/immutable/`, fonts under
`_next/static/immutable/media/`, images under `images/`, and videos
under `videos/`.

Asset references were localized to relative paths (`./_next/...`,
`./images/...`, `./videos/...`, and relative paths in CSS/JS) so the
mirror works from the GitHub Pages subpath
<https://sreapnspsgaonspns.github.io/muse-ai-mirror/> rather than only
at a domain root. Visible page content was not bannered or redesigned.

## Limitations

- This is a static mirror of one pre-login landing page, not a crawl
  of muse.ai and not a working Muse app.
- The live page is a JavaScript app. Its login flow, account APIs,
  server navigation/RSC data and other backend behaviour require
  muse.ai's own domain and servers, so they do not work from this
  mirror. The login form in the mirror is therefore non-functional;
  nothing was submitted to or from it while making the mirror.
- Internal page links that are not part of this single page
  (`/blog`, `/blog/how-we-designed-muse`, `/blog/security-and-safety-for-ai-agents-our-approach-with-muse`,
  `/business`, `/security-and-privacy`) were pointed back to the
  original `https://muse.ai/...` URLs instead of to non-existent
  mirror paths.
- External links (for example Meta/Facebook privacy and terms links
  already present on the page) are unchanged.
- Some interactive or dynamically loaded content may be missing or
  inert offline. The server-rendered landing content and its CSS,
  fonts, images and videos are mirrored.

## Attribution and rights

All content, branding, media and software on the mirrored page belong
to Meta / Muse and their respective rights holders. This repository
is an unauthenticated page mirror for reference; it is not affiliated
with, endorsed by, or a substitute for the official site at
<https://muse.ai/>.

## Publishing note

This repository is public only because GitHub Pages on a free plan
requires a public repository.
