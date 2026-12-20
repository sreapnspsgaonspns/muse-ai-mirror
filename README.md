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

## Animation fix (separate from the original fetch)

The first published mirror rendered the server HTML/CSS correctly but
its animations were inert: the hero rotating phrases stayed on the
first phrase, the avatar videos stayed paused, and the six feature
visual panels stayed empty. Diagnosis found only original-code/path
problems, fixed as follows (no animation code was rewritten):

- The Turbopack runtime defaulted its chunk base to the absolute
  `/_next/` path, which 404s under the GitHub Pages subpath, so
  dynamically loaded client chunks (hero phrase cycler, feature
  visuals, avatar videos) never booted. The runtime fallback base and
  an inline `TURBOPACK_CHUNK_BASE_PATH="./_next/"` now resolve chunk
  URLs relative to this subpath.
- Root-absolute asset strings inside the original JS chunks
  (`/images/...`, `/videos/avatars/...`) and the `srcSet` 2x entries
  in `index.html` were rewritten to relative `./images/...` /
  `./videos/...` paths (53 replacements across 4 JS chunks and
  `index.html`, plus 1 dynamic-CSS prefix in another chunk).
- The feature visuals are loaded by the original JS from template
  URLs (`/images/landing/<feature>.webp`) and were never part of the
  static HTML, so they had not been downloaded. Added from muse.ai:
  `approvals`, `browser`, `goals`, `messaging`, `secure-storage`
  (light + dark, 1x + @2x), `connectors` (light, 1x + @2x), the
  remaining rebus inline-icon set (@2x for all icons, plus
  `icon-clock`, `icon-laptop`, `icon-notebook`, `icon-pencils`,
  `icon-clipboard`, `e-03` at 1x), and the App Store / Play Store QR
  images — 40 files, about 14 MB. A later live check found the
  en-US locale catalog overrides `messaging` with
  `en_US/messaging`, so the 4 files under `images/landing/en_US/`
  (`messaging.webp`, `messaging@2x.webp`, `messaging-dark.webp`,
  `messaging-dark@2x.webp`, about 4.8 MB) were added as well —
  44 files in total for this fix.

All animations that work in the live mirror are the original site's
own CSS/JS/videos; no fallback animation code was added. Behaviour
that genuinely requires muse.ai servers (login/session APIs, RSC
navigation) remains non-functional in the mirror, as described under
Limitations. The original fetch timestamp above is unchanged.

## Attribution and rights

All content, branding, media and software on the mirrored page belong
to Meta / Muse and their respective rights holders. This repository
is an unauthenticated page mirror for reference; it is not affiliated
with, endorsed by, or a substitute for the official site at
<https://muse.ai/>.

## Publishing note

This repository is public only because GitHub Pages on a free plan
requires a public repository.
