# Birding Gallery

A static birding gallery for a public Google Photos album. It reads species
notes, capture times, and GPS coordinates; generates responsive WebP images;
groups photos by species; and provides search, a grid, a clustered map, and a
lightbox.

The album URL is used only by the import script. It is never written to the
generated data or rendered on the site.

## Quick start

```bash
npm install
cp .env.example .env
# set BIRD_ALBUM_URL in .env
npm run import:birds
npm run dev
```

The album must be public. You can also pass the URL directly:

```bash
npm run import:birds -- --album "https://photos.app.goo.gl/..." --force
```

`scripts/import-birds.mjs` writes `src/lib/data/birds.json` and optimized images
under `static/birds/`. Re-running reuses existing output and only processes new
photos. `--force` re-downloads and re-renders everything.

## Configuration

- `BIRD_ALBUM_URL` — the public Google Photos shared album URL. Used only by the
  import script; the site has no runtime Google dependency.
- `src/lib/config.ts` — title, description, optional home link, and optional
  source repository link.
- `src/app.css` — design tokens and global styles.

## Import pipeline

For each photo the importer:

1. Reads the species note, capture time, and timezone from the public album.
2. Downloads the original temporarily to read EXIF GPS.
3. Reverse-geocodes new coordinates through Nominatim, one request per second.
4. Writes 400/800/1600px WebP variants.
5. Removes visually duplicate photos by perceptual hash.
6. Writes `src/lib/data/birds.json`.

Photos with no note remain individual “Unidentified bird” entries. Species with
different capitalization or spacing share one card and one map location.

## Deploy

Create a Cloudflare Pages project, preferably named `birding`. Add the repository
secrets:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`
- `BIRD_ALBUM_URL` — the public Google Photos album URL; used only by the sync
  workflow

The workflows use `--project-name=birding`; change that if your project name
differs.

Add a custom domain to the Pages project. If the zone is on Cloudflare, the
required record is:

| Type  | Name      | Content             | Proxy   |
| ----- | --------- | ------------------- | ------- |
| CNAME | `birding` | `birding.pages.dev` | Proxied |

Point it at your actual project URL if it is not called `birding`.

The sync workflow runs daily at 06:17 UTC and commits only when the album or
generated data changed. Pushes made with the default `GITHUB_TOKEN` do not
trigger the deploy workflow, so the sync deploys directly.

Optional: if `main` requires signed commits, add a passphrase-less SSH signing
key as `SSH_SIGNING_KEY` and register the public key as a signing key on GitHub.

To preserve old links, add a redirect on the old site:

```text
/birding/* https://birding.example.com/:splat 301
```

## Commands

```bash
npm run dev
npm run check
npm run lint
npm run build
npm run import:birds
npm run import:birds -- --force
```
