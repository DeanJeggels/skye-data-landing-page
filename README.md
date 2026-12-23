# Skye Data: Landing Page

Static single-page site for **skye-data.net**. Brand colours and fonts are taken directly from the app's `globals.css` (cyan `#22d3ee` accent on `#0a0e14`, Inter + JetBrains Mono).

## Files
- `index.html`: the landing page, self-contained (Google Fonts via CDN, no build step)
- `book.html`: Cal.com booking embed
- `contact.html`: contact form → n8n workflow "Skye Data Contact Form" (webhook `skye-contact-c16591de361a`)
  → Supabase `fdr_leads` + Gmail notify to team@. No auto-reply.
- `calculator.html`: readout-burden cost calculator (vanilla JS, no build). Form posts to n8n workflow
  "Skye Data Calculator Leads" (webhook `skye-calculator-43c2722636d4`) → inserts into `fdr_calculator_submissions`
  (Supabase project "Skye Data", with the service key; the public key cannot insert) → Gmail notify to team@. No auto-reply.
- Both forms carry a Cloudflare Turnstile widget (the sitekey is in each page; the secret is an n8n credential).
  n8n checks the token with Cloudflare (hostname must be skye-data.net) and the field limits, and HTML-escapes
  every field before it goes into an email. Anything else gets HTTP 400. Changed 26 Nov 2026 after the old
  webhook addresses were probed with junk and injection strings.
- The widget behind the sitekey must list `skye-data.net` under Hostname Management in Cloudflare. If it does not,
  Cloudflare answers error 110200 and nobody can send. When the check fails for any reason, both forms say so and
  offer an email that already holds what was typed.
- Both forms carry a short privacy notice (POPIA section 18): who is responsible and the address, what is needed and why,
  where it goes, how long it is kept, and the person's rights. Keep the two copies the same, and update them if the
  providers behind the forms change (Render and Supabase in Frankfurt, Google email, Cloudflare Turnstile, Anthropic).
- `favicon.ico`

## Deploy via Netlify (recommended, already in your stack)
1. `git init && git add -A && git commit -m "Skye Data landing"` then push to a GitHub repo (e.g. `skye-data-landing`).
2. Netlify → **Add new site → Import from GitHub** → pick the repo. Build command: *none*. Publish directory: `.` (root).
3. Netlify → **Domain management → Add custom domain** → `skye-data.net` (add `www` too).
4. Add DNS records where `skye-data.net`'s DNS is managed (your registrar):
   - apex `@` → **A** `75.2.60.5` (or an ALIAS/ANAME to `<your-site>.netlify.app`)
   - `www` → **CNAME** `<your-site>.netlify.app`
   - **Do NOT remove the Google MX records**, or `team@skye-data.net` email breaks. Only add the web records alongside them.
5. Netlify auto-provisions HTTPS once DNS resolves.

## Alternative: GitHub Pages
- Repo → **Settings → Pages** → deploy from branch, root. Add custom domain `skye-data.net`.
- DNS: apex **A** records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `www` **CNAME** → `<user>.github.io`. Keep MX intact.

## Xero
Set the Xero app's **Company or application URL** to `https://skye-data.net` once live.

## Editing notes
- Copy is value-led by design: no Skye pricing and no "cheaper than" claims anywhere on the site.
  The calculator shows only the visitor's own costs. Keep it that way.
- Calculator seed figures (R8,000/outsourced readout, 0.6 h daily readout, 70 kg fuel waste) are
  editable defaults, not research-backed constants. Muller owns whether they change.
- All colours are CSS variables: `:root` in `styles.css` (site) and `.sheet` in `calculator.html` (worksheet).
