# Impressum – Agentur-Credit (20 Entwürfe)

Twenty animated design options for the "Konzept, Design und Umsetzung" credit section on the Impressum page.

- `index.html` – shows all twenty designs together
- `designs/01-welle.html` – light card with a flowing wave panel
- `designs/02-spotlight.html` – cursor glow, the three steps light up on scroll
- `designs/03-glas.html` – frosted glass card over slowly drifting colour blobs
- `designs/04-rahmen.html` – gradient frame that draws itself on scroll
- `designs/05-leiste.html` – compact pill bar with a soft light sweep
- `designs/06-magazin.html` – editorial magazine layout with large serif type and three columns
- `designs/07-tiefe.html` – dark card that tilts in 3D with the mouse, logo floats above
- `designs/08-netz.html` – dark background with a calm network of points and lines that reacts to the mouse
- `designs/09-holo.html` – light card with an iridescent hologram foil behind the logo
- `designs/10-diagonale.html` – dark and light halves split by a diagonal edge that shifts on hover
- `designs/11-grossschrift.html` – oversized headline with a slow colour sweep through the letters
- `designs/12-raster.html` – Swiss grid layout over a dot grid with a soft light band
- `designs/13-atelier.html` – classic cream card with double border and italic serif type
- `designs/14-code.html` – code editor window showing the credit as code with a blinking cursor
- `designs/15-horizont.html` – light card with a brand-coloured sky, curved horizon and the logo badge on it
- `designs/16-stapel.html` – main card with two coloured cards behind it that fan out on hover
- `designs/17-magnet.html` – calm layout with a round button that is pulled toward the mouse
- `designs/18-bento.html` – bento tile grid with logo, title, year, name and button tiles
- `designs/19-signal.html` – dark panel with a glowing location point and signal rings spreading out
- `designs/20-wende.html` – card that flips on hover or tap: logo and title in front, name and button on the back
- `assets/lm-logo.png` – logo (cropped from a screenshot; swap in the original file for best sharpness)

## Using a design in WordPress / Elementor

Each design file is self-contained. Copy the `<style>` block, the `<section>` and (for 02, 04, 07, 08, 17 and 20) the `<script>` into an HTML widget. Then:

1. Replace `../assets/lm-logo.png` with the logo URL from the media library.
2. Check the agency link (`https://www.landsberger-medienagentur.de`) and change it if needed.

All animations switch off automatically for visitors who have reduced motion turned on.

## Removed designs – do not repeat

These directions were rejected. New designs should not reuse their idea:

- Aura – dark card with a rotating light border
- Laufband – full-width black band with scrolling outline text
- Signatur – logo that writes itself like a signature, then a line
- Stempel – round badge with a text ring turning around the logo
- Auftritt – compact card where everything appears in sequence and replays on hover
- Neon – glowing neon-sign lettering on a dark wall with a flickering word
- Topografie – flowing contour lines as a background (design 19 now uses signal rings instead)
