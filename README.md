# usectl — YC Summer 2026 pitch page

A single-file static page that tells the "Software for Agents" story for the Y Combinator Summer 2026 application.

## Deploy via usectl CLI

```bash
# 1. push this folder to a fresh GitHub repo
git init
git add .
git commit -m "yc s26 pitch page"
git branch -M main
git remote add origin https://github.com/<you>/yc-pitch
git push -u origin main

# 2. create the project on usectl (auto-detects as static site)
usectl projects create \
  --repo https://github.com/<you>/yc-pitch \
  --name yc-pitch

# 3. trigger the build
usectl deploy --project yc-pitch

# 4. watch the build live
usectl logs --project yc-pitch --follow

# 5. live at:
# https://yc-pitch.usectl.app
```

## What's on the page

- "Software for Agents" headline (matches Aaron Epstein's Summer 2026 RFS)
- Direct quote of the RFS pinned in a sidebar
- 4-card pitch grid: problem / what we built / why we win / market
- "Why now" section
- Live animated terminal showing an agent deploying through usectl MCP
- Brand mark, agent-friendly fonts (Space Grotesk + JetBrains Mono)
- Closing tagline: "Pay for the metal. Not the meter."

## Files

- `index.html` — the entire page, single file, no build step
- (`Dockerfile` not needed — usectl auto-detects static sites)
