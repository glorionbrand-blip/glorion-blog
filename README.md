Glorion Blog - Minimal Hugo project (ready to deploy)

Contents:
- config.yaml : site configuration
- netlify.toml : build config for Netlify
- layouts/ : Hugo templates (minimal theme)
- assets/ : css
- content/posts/ : example article
- .github/workflows/auto-article.yml : GitHub Actions workflow to auto-generate posts via OpenAI (requires secret OPENAI_API_KEY)

Quick start (no local Hugo required):
1. Create a new GitHub repository (public).
2. Upload the contents of this ZIP into the repo root (upload extracted files).
3. In GitHub repository Settings → Secrets → Actions add: OPENAI_API_KEY with your OpenAI API key.
4. Connect your repo to Cloudflare Pages or Netlify:
   - For Cloudflare Pages: connect GitHub repo, set Build command: `hugo --minify -d ./public` (or `hugo --minify`), leave deploy command empty or `echo "Deploying..."`
   - For Netlify: Connect repo, Netlify will read netlify.toml
5. The site will be built automatically. The Actions workflow will generate and commit one article per day (cron).

Notes:
- This project uses a minimal built-in theme (simple-theme) implemented in layouts/ for 100% offline compatibility.
- The auto-generation workflow uses the OpenAI API. Make sure you add OPENAI_API_KEY in repo secrets.
- You can disable the workflow by removing the file under .github/workflows.
