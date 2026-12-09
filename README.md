# Golden Cedar proposals

Client proposals served at https://proposals.goldencedarcollective.ca

## Adding a proposal
1. Build the proposal with the gc-call-to-close skill and run `embed_assets.py` so it's one file.
2. Save it as `public/<client>-<random4>/index.html`, for example `public/riverbend-7k2f/index.html`.
3. Commit and push. Cloudflare deploys it (or run `npx wrangler deploy`).
4. Send the client https://proposals.goldencedarcollective.ca/riverbend-7k2f/

Every page is sent with `X-Robots-Tag: noindex` and the template has a noindex meta tag, so proposals stay out of search.
Remove a client's folder once the project is signed or declined.

## Deploys
Cloudflare Workers Builds is connected to this repo: every push to `main` runs `npx wrangler deploy` and updates the live site.
All contact links use hello@goldencedarcollective.com.
