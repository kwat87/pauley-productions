# pauleyproductions.com — static site

Static export of the WordPress site that ran on the on-prem server (`kwat-server`),
migrated 2026-07-29. Deploys to Cloudflare Pages; there is no PHP, database, or
build step — what's in this repo is what gets served.

## Deployment

Cloudflare Pages project `pauley-productions`, auto-deploying `main` from
`kwat87/pauley-productions`. No build command; the build output directory is the repo
root. Pages natively does everything this site needs: `/about-us/` resolves to
`/about-us/index.html`, unmatched paths get the root `404.html` with a real 404 status,
and `_redirects` is honored.

**The domain has not been cut over.** `pauleyproductions.com` is still Cloudflare-proxied
to the on-prem WordPress box — `/wp-json/` and `/wp-login.php` answer live there. Only
`pauley-productions.pages.dev` serves this repo. Cutover means adding
`pauleyproductions.com` and `www.` to the project's Custom domains, after which
`_redirects` takes over from the WordPress Redirection plugin; the on-prem site should
come down at the same time.

A `wrangler.jsonc` and `.assetsignore` briefly lived here, added on the assumption that
the deploy ran `npx wrangler deploy`. It doesn't — that is the Workers build flow, and
both files are Workers-static-assets mechanisms that Pages ignores outright. They were
removed. The practical consequence of having no `.assetsignore`: Pages uploads every file
in the repo, so this README is publicly served at `/README.md`. Don't put anything here
you would not publish.

## Where the videos are

They are **not** in this repo, deliberately. The wedding films are 12.9 GB and already
live in S3, served through CloudFront at `https://media.pauleyproductions.com`. Every
`<video src>` in this export points there.

That was the single biggest win of the migration: WP Offload Media had genuinely copied
the media to S3 years ago, but never rewrote the URLs baked into post content, so the
live site was streaming 500–900 MB files off the on-prem box while identical S3 copies
sat unused. Rewriting those URLs is what took the site from 14 GB to ~30 MB.

Object keys carry a `DDHHMMSS` version segment that the old origin URLs lacked
(`/2016/08/25223329/file.mp4` vs `/2016/08/file.mp4`), so the rewrite was a per-file
mapping from the site's `as3cf_items` table, not a string replace. The tooling lives in
the ops repo at `tools/wp-migration/rewrite-media-urls.py`.

## What was dropped

- **Visual Form Builder** and its three forms (Contact Us, Online Agreement, Client
  Questionnaire). No submission since 2017-10-06. The 509 historical entries were
  exported before decommissioning — they contain customer email addresses, so they are
  kept **outside** version control.
- **`/contract/` and `/questionnaire/`** — the pages that embedded those forms.
  Redirected to `/` in `_redirects`.
- **Comments.** 168 posts had comments open but only 7 comments existed in the site's
  lifetime. Comment forms in the exported HTML post to `/wp-comments-post.php`, which
  no longer exists; they are inert.

## Known-inert references

The export still contains WordPress plumbing URLs that resolve to nothing: `xmlrpc.php`,
`/wp-json/*`, `wp-emoji-release.min.js`, `wp-comments-post.php`. They are harmless —
unused endpoints and one cosmetic emoji script — and were left rather than hand-edited
across 224 files. Strip them if a console 404 bothers you.

## Re-running the export

    wget --mirror --page-requisites --convert-links --adjust-extension \
         --reject 'mp4,webm,mov,avi,m4v' -e robots=off \
         https://pauleyproductions.com/

Start from the **apex** domain: `www.` 301s to it, and wget will not follow links to a
different host without `--span-hosts`, so starting at `www.` mirrors exactly one page.
The `--reject` list is what stops it pulling 12.9 GB of video.
