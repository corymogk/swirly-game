# swirly-game --- Color Current

A small, mobile-friendly tile-matching puzzle that runs in a web browser. Match adjacent tiles by their symbol and color, build large groups, and clear the board.

This is a **fan-made, Swirl-inspired project**. It is not affiliated with or endorsed by SEGA and does not use SEGA artwork or assets.

## Play

Open the game in a browser, or publish it with GitHub Pages. No installation, build step, or external library is required.

- Tap a tile to preview its connected group.
- Tap a highlighted tile in that group again to clear the group.
- Matching tiles connect horizontally or vertically—not diagonally.
- After a clear, tiles fall down and remaining columns shift left.
- Each tile has a symbol as well as a color, so you can match by symbol.

## Modes and scoring

**Practice** has no move limit or score target.

**Level challenge** asks you to reach 1,200 points within 18 moves.

Your personal best score is saved separately for each mode in this browser.

The current prototype uses these scoring rules:

- Groups of two or more: `group size × group size × 10` base points.
- Groups spanning multiple columns: an additional 25 points for each column beyond the first.
- A single tile: −100 points.
- Clearing the board: doubles your nonnegative score.

These are the rules implemented in this project; they are not a claim to reproduce every rule from the original *Swirl* game.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

## Publish with GitHub Pages

1. Add `index.html` to the top level of your GitHub repository and commit it to the `main` branch.
2. Open the repository’s **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/(root)` folder, then save.
5. Once deployment finishes, open the site link shown in the Pages settings.

## Customize

The tile symbols and colors are defined in the `TILES` array in `index.html`. The board size, level target, and move limit are set near the top of the script.

## Accessibility

Tiles use high-contrast symbols in addition to color, and include accessible labels. The game is designed for touchscreens and supports reduced-motion preferences.

## License

No license is specified yet. Add a `LICENSE` file before granting others permission to reuse, modify, or distribute the project.
