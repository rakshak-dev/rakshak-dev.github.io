# rakshak.dev on GitHub Pages

This repository publishes [rakshak.dev](https://rakshak.dev), the home page of Rakshak D S. It holds no source code.

The site is built privately and served by Cloudflare at `origin.rakshak.dev`. Every 10 minutes the workflow in
`.github/workflows/publish.yml` checks that copy's `version.json`. When the build has changed, it downloads every
file listed in `files.txt`, checks that none are empty and that the version matches, and deploys them to
GitHub Pages. `last-build.txt` records the build it last published.

The workflow only reads public URLs, so the repository has no secrets. To publish straight away, run the workflow
from the Actions tab.

Why the site lives here rather than on Cloudflare: [My site was being served to India from Marseille](https://rakshak.dev/writing/served-from-marseille/).
