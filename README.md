# Habitat Studio website

Website for **Habitat Studio** (landscape architecture and urban ecology, Szczecin) at **habitatstudio.pl**.

## What's here now

| Path | What it is |
|---|---|
| `landing/` | The temporary holding page: logo, a PL/EN line, and a contact button (`info@habitatstudio.pl`). This is what is live on habitatstudio.pl. |
| `landing/assets/logo.svg` | **The logo. One file.** Replace it to change the logo everywhere. |
| `brand/` | Original logo files, kept for reference. |
| `.github/workflows/deploy-landing.yml` | Publishes `landing/` to GitHub Pages on every push to `main`. |

The full site will be built in its own folder (for example `site/`) next to `landing/`. While it is being built, the holding page stays live. On launch day, change the `path:` in the deploy workflow to the full site's output and the holding page is retired. Nothing in `landing/` needs to be deleted for that.

## Changing the logo

1. Export the new logo as SVG (preferred) and save it over `landing/assets/logo.svg`.
   Keep the artwork tightly cropped (no big white margin) so it sits centred.
2. If it is not the same proportions, update `width`/`height` on the `<img class="logo">` in `landing/index.html` to the new file's size (only used to avoid layout jumps).
3. Only have a PNG? Save it as `landing/assets/logo.png` and change `logo.svg` to `logo.png` in that same `<img>` line. Use a transparent background and at least 900 px wide.

## Changing the text

All text is in `landing/index.html`: the Polish line (`.tagline`), the English line (`.tagline-en`), the button, and the footer. Colours are at the top of the `<style>` block (`--paper`, `--ink`, `--moss`, `--soil`).

## Hosting and domain

Hosted on GitHub Pages, with the custom domain `habitatstudio.pl`. DNS steps are in the pull request that added this page. In short: four `A` records and four `AAAA` records on the root domain, plus a `CNAME` for `www`, pointing at GitHub. **Email (Google Workspace `MX`, SPF/DKIM `TXT`) is not touched.**
