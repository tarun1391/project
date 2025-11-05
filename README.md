# Landing Page — Grid-only Replica

## What this is
A small landing page project that replicates the provided design using **only CSS Grid** for layout (no Flexbox, no frameworks). It includes:
- Responsive layout for mobile / tablet / desktop using CSS Grid + media queries.
- Fluid sizing using `clamp()` and relative units.
- At least two hover interactions (buttons and cards).
- Dark / Light mode toggle with keyboard accessibility and saved preference.
- A short developer note in `styles.css` commenting the toughest class.

## Files
- index.html — main markup
- styles.css — all styling & responsive rules (grid-only)
- resources/ — extracted from provided `Resources.zip` (if any)
- README.md — this file

## Approach
I chose to structure the page as a grid at every level (page root, header, hero, features, footer). The visual card stack in the hero is implemented as a grid of rows to mimic the card layers from the reference. Responsiveness is achieved by changing `grid-template-columns` at breakpoints and using `clamp()` for font/padding sizes.

## Struggles / Toughest moment
The toughest class to get right was `.hero` — balancing two-column vs single-column layouts, aligning the card stack, and keeping consistent spacing across breakpoints using only CSS Grid took the most time and many iterative tweaks. See the comment inside `styles.css`.

## Known issues
- The project intentionally avoids using images; if the reference contains specific images, place them inside `resources/` and update the markup.
- Some fine visual pixel-matching may still differ slightly from the reference; spacing and type scale are tuned to be practical and responsive.

## How to run
Open `index.html` in a browser.

