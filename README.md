# GitBeast

**Your GitHub has a creature.**

GitBeast transforms a public GitHub profile into a playful, shareable digital creature. It reads a profile's public repositories, stars found in a sample, followers, programming languages, and a small sample of recent public events to generate a creature identity.

<p align="center">
  <strong>Summon yours. Download your specimen. Challenge your friends.</strong>
</p>

## Features

- Look up any public GitHub username. No account or token required.
- Procedurally generated SVG creature with visual variations.
- Creature species, personality, level, and rarity signal.
- Dominant programming-language "DNA".
- Public profile and repository statistics.
- Downloadable PNG specimen card.
- Copyable share text and a dynamic Shields.io badge for GitHub profile READMEs.\n- Shareable deep links that load a username automatically.
- Responsive layout with no build step or dependencies.
- Static hosting, including GitHub Pages.

## Try it

Open the live site after enabling GitHub Pages, or run it locally:

1. Clone this repository.
2. Open `index.html` in a modern browser.

For a local server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Publish with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`.
4. Save and wait for the deployment.\n\nAfter publishing, summon a profile and use **COPY README BADGE** to add its live level/species badge to a GitHub README.
5. Your site will be available at `https://its-Fatema.github.io/gitbeast/`.

## How it works

GitBeast uses GitHub's public REST API directly from the visitor's browser. It samples up to 100 recently updated public repositories to calculate stars and language mix. Recent public events provide a small activity bonus when the endpoint is available.

The creature seed is deterministic for the same profile snapshot. As public profile data changes, the creature can evolve.

### Important limitations

- Anonymous GitHub API requests are rate-limited. If the limit is reached, wait and retry.
- Repository stars and language distribution are calculated from the sampled repositories, not necessarily every repository on a large account.
- Private repositories and private contribution activity are not visible.
- The level is for fun. It is not a measure of skill, code quality, or developer productivity.
- GitBeast does not collect, store, or transmit profile data to a backend.

## Contributing

Ideas and pull requests are welcome. Useful contributions include:
- New creature shapes, species, palettes, and traits.
- Creature-vs-creature profile comparisons.
- Profile README badges or embeddable specimen cards.
- Better offline demo data and tests.
- Accessibility and localization improvements.

Please keep the app lightweight and client-side unless a backend is clearly necessary.

## License

MIT. See [LICENSE](LICENSE).
