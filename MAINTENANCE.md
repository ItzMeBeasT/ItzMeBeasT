# Profile maintenance

## Assets

- `assets/hero-animated.svg` — animated GitHub-hosted hero
- `assets/hero-static.svg` — fallback hero
- `assets/engineering-map.svg` — engineering system illustration
- `assets/footer.svg` — animated footer
- `assets/contributions/snake-*.svg` — contribution signal fallbacks

The SVGs use SVG SMIL and static vectors without JavaScript or external CSS. GitHub may reduce or suppress animation, in which case the static fallback or the SVG's baseline state remains visible.

## Contribution animation

The workflow in `.github/workflows/snake.yml` runs on a daily schedule, on pushes to `main` or `master`, and through manual dispatch.

It generates both light and dark outputs from the profile owner's actual public contribution calendar. Generated assets are copied into `assets/contributions/` and published to the `output` branch for direct reuse.

After merging this repository into a profile repository:

1. Ensure Actions permissions allow read and write repository content.
2. Run **Generate contribution snake** once from the Actions tab.
3. Keep the workflow branch setting aligned with the repository's default branch.
