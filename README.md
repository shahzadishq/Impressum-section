# Impressum – Agentur-Credit (5 Entwürfe)

Five animated design options for the "Konzept, Design und Umsetzung" credit section on the Impressum page.

- `index.html` – shows all five designs together
- `designs/01-welle.html` – light card with a flowing wave panel
- `designs/02-spotlight.html` – cursor glow, the three steps light up on scroll
- `designs/03-glas.html` – frosted glass card over slowly drifting colour blobs
- `designs/04-rahmen.html` – gradient frame that draws itself on scroll
- `designs/05-leiste.html` – compact pill bar with a soft light sweep
- `assets/lm-logo.png` – logo (cropped from a screenshot; swap in the original file for best sharpness)

## Using a design in WordPress / Elementor

Each design file is self-contained. Copy the `<style>` block, the `<section>` and (for 02 and 04) the `<script>` into an HTML widget. Then:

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
