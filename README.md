# OpenSource Atlas 1000+

Mobile-first HTML5 open-source repository discovery site.

## Directory model
- 20 technology categories
- Live GitHub public repository search
- Up to 100 repositories per category (subject to GitHub search/API limits)
- Deduplication across categories
- Search, category filters, star sorting and metadata display
- JSON export of the loaded catalogue
- Termux-safe clone command generator
- Browser local cache
- Static Netlify deployment; no backend or API key

The interface's **1,000+** target is reached by loading repositories from multiple categories. The exact unique count is displayed after fetching; overlaps between categories are removed. Anonymous GitHub API rate limits apply. Load-all runs category requests sequentially with a delay to reduce rate-limit failures. If GitHub limits requests, wait and load remaining categories later.

## Install button
The button generates a `git clone` command only. It does not execute upstream scripts or dependencies automatically. Review upstream documentation, license, maintainers, and security posture before running code.

## Netlify deployment
1. Push this directory to a GitHub repository.
2. Netlify → Add new project → Import an existing project.
3. Choose the repository and branch.
4. Build command: empty.
5. Publish directory: `.`.
6. Deploy.

Alternatively, drag the extracted directory into https://app.netlify.com/drop.

## Local preview
Use any static server, for example:
```bash
python -m http.server 8080
```
Open `http://127.0.0.1:8080`.

## Termux
```bash
pkg update -y
pkg install -y python
cd ~/opensource-atlas-1000
python -m http.server 8080
```
