# Next.js and Vercel

Use these defaults for new App Router projects. Apply only the sections relevant to the request. Preserve existing project conventions and leave the upstream starter unchanged.

## Rendering and UI

- Keep page content in Server Components. Isolate interactive controls such as theme toggles and copy buttons. Verify public content in the initial HTML and check prerendering in the production build.
- Prefer shadcn/ui on Base UI and canonical Tailwind utilities when equivalent. Load Inter and Fira Code with `next/font`. Follow the system theme until the user chooses light or dark. Check first paint and reload for theme flashes. Respect reduced motion.
- Use `next/image` with dimensions or a sized container. Set `sizes` for responsive images. Use `loading="eager"` for an immediately visible avatar and leave offscreen images lazy. Compare delivered bytes before opting out of optimization.

## Multilingual sites

- Use `next-intl` with `localePrefix: 'as-needed'`. For English and Chinese, use `/` and `/zh`. An explicit locale wins, then the saved preference, browser language and finally English. Link to `/en` to switch back to English when a Chinese preference is saved.
- Keep locale redirects away from static files, metadata and API routes. Check both `localhost` and `127.0.0.1` with the production server bound to each host. If a loopback rewrite changes host and redirects back to itself, try `skipProxyUrlNormalize` and retest navigation and query strings.

## Public sites

- Replace starter identity, favicon and placeholder links. Check README and license attribution against actual ownership. Set localized titles, descriptions, canonical URLs, language alternates, Open Graph and Twitter cards. Use accurate JSON-LD, such as `Person` for a profile.
- Generate a sitemap of canonical public URLs with language alternates and reference it in `robots.txt`. Return HTTP 404 with a localized link home for unknown paths.
- If agents are an audience, add `public/llms.txt` with a “When to use this site” section, concrete tasks and authoritative links. For Markdown-aware 404s, keep status 404, honor `Accept: text/markdown` and send `Vary: Accept`. Keep the homepage concise.

## Deployment and checks

- Prefer Vercel Git deployments with framework defaults. Set the function region once per project near the data source (`sin1` for Singapore). Use `vercel.json` only for settings that need version control. Static content uses the global CDN.
- When monitoring is requested, check the plan and usage costs. Mount Web Analytics and Speed Insights once in the root layout and verify events after deployment.
- Run the project's typecheck, lint, tests and build as available. After an authorized deployment, verify the live commit, redirects, locale preferences, HTML, assets and 404s. For Is Agentic, confirm the scan timestamp is newer than the deployment. Avoid adding pages or filler solely for a score.
