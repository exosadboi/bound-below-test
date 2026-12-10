# Project templates

Each template: **Intake** (ask only what is unknown), **Bare minimum** (goes into the
"Standards" checklist), **Best practice** (checked in audits), **Records** (facts block keys),
**Extra blocks**. Defaults favour free, simple, well-documented options; prefer tools the user
already has in the hub.

---

## website
A mostly static site: portfolio, landing page, docs, small business, game homepage.

**Intake**
- What is it for and who visits? What should a visitor do (contact, buy, sign up, read)?
- Pages needed? Content and images ready, or to be written?
- Domain name owned? (default: use the free host subdomain first)
- Hosting (default: GitHub Pages, Cloudflare Pages or Netlify)
- Forms, payments, login or a CMS needed? (any "yes" may make it a **web app**)
- Brand: colours, logo, fonts, examples they like

**Bare minimum**
- Repo created, deploys automatically from the main branch
- Live URL works over HTTPS
- Works on phone and desktop (tested at 360px and 1280px)
- Every page has a title, meta description and social preview image
- Favicon / app icon
- Contact or call-to-action works end to end
- Basic accessibility: alt text, readable contrast, keyboard navigable
- Privacy note if it collects anything (forms, analytics)

**Best practice**
- Lighthouse 90+ for performance, accessibility, SEO
- Images compressed (WebP/AVIF), lazy-loaded
- Custom domain with DNS recorded; www and apex both redirect correctly
- Simple analytics (privacy-friendly, e.g. Plausible or Cloudflare Web Analytics)
- 404 page; sitemap.xml and robots.txt
- Uptime monitor on the live URL
- README says how to run locally and deploy

**Records:** Live URL, Domain, Registrar, DNS provider, Hosting, Deploy branch, Analytics, Last deploy
**Extra blocks:** `services` (live site, domain expiry)

---

## web app
Has users, data, a backend, logins or payments.

**Intake**
- Core job in one sentence; the 1 to 3 key user flows
- Who signs in and how (email, Google, GitHub)? Roles?
- What data is stored, and is any of it personal or payment data?
- Stack preference (default: Next.js or SvelteKit + Supabase/Postgres, deployed on Vercel/Netlify/Cloudflare)
- Payments? (default: Stripe) Email sending? (default: Resend/Postmark)
- Budget for hosting and services per month

**Bare minimum**
- Everything in **website** bare minimum
- Separate dev and production environments; secrets in env settings, never committed
- Auth works, including password reset / logout
- Database schema in the repo (migrations); backups on
- Input validated on the server; access rules so users only see their own data
- Errors are logged somewhere you will see (e.g. Sentry)
- One automated test for each key flow, run on every push (CI)

**Best practice**
- Rate limiting on auth and write endpoints
- Dependency updates (Dependabot/Renovate)
- Staging deploy per pull request
- Terms + privacy policy if public; cookie notice where required
- Cost alerts on hosting and APIs
- Data export / account deletion path

**Records:** Live URL, Staging URL, Database, Auth provider, Env/secret location, Error tracking, Payments account, Monthly cost
**Extra blocks:** `services` (app, API, database, auth, email, payments)

---

## game
**Intake**
- Genre, core loop in one sentence, and target session length
- Platform: browser/PWA, desktop (Steam/itch.io), mobile stores?
- Engine/framework (default for browser: plain JS/Canvas, Phaser or Godot web export)
- Art and audio: made by you, bought, or generated? Licences?
- Save data: local only, or cloud/accounts?
- Who playtests and how do they get builds?

**Bare minimum**
- Repo with version number shown in-game and in a version file
- Playable build reachable from one link
- Core loop playable start to finish (win/lose or run end)
- Save/load works and survives an update
- Every asset's source and licence recorded (fonts, art, sound)
- Works on the target devices and input (touch / keyboard / controller)
- Changelog or log entry for every build

**Best practice**
- Separate test and release channels (e.g. a -test repo and a main one)
- Playtest feedback captured in one place with dates
- Performance target (e.g. 60 fps on a mid-range phone) checked each release
- Settings: volume, controls, accessibility (colour-blind safe, text size)
- Basic analytics or a simple crash/error report path
- Store page / itch.io page with screenshots, trailer, description
- Save-data migration when the format changes

**Records:** Current version, Test build URL, Release URL, Engine, Target devices, Save format version, Asset licences location
**Extra blocks:** `checklist` "Playtest feedback"

---

## home server / self-hosted
**Intake**
- Hardware (model, CPU, RAM, disks) and OS (e.g. Unraid, TrueNAS, Proxmox, Ubuntu)
- Services wanted (media, files, photos, backups, home automation…)
- How you reach it from outside (default: Tailscale; alternatives Cloudflare Tunnel, WireGuard)
- Who else uses it?
- What data on it would hurt to lose?

**Bare minimum**
- Hostname, LAN IP (reserved in the router) and OS recorded
- Each service listed with its port, URL and what it is for
- Remote access works without opening router ports (VPN or tunnel)
- Admin passwords in a password manager; default passwords changed
- Automatic OS and container updates, or a monthly update routine
- Backups of important data, with at least one copy off the server (3-2-1 rule), and a tested restore
- Status page or monitor (e.g. Uptime Kuma) linked in the hub

**Best practice**
- Services in Docker Compose (or equivalent) with the compose files in a git repo
- Reverse proxy with HTTPS for local names (Caddy, Nginx Proxy Manager, Traefik)
- UPS, and disk health (SMART) alerts
- Notifications for down services and failed backups (ntfy, email, Discord)
- Firewall on; SSH key-only login
- A "rebuild from scratch" note: what to reinstall and in what order

**Records:** Hostname, LAN IP, OS + version, Hardware, Remote access method, Reverse proxy, Backup target, Backup schedule, Last restore test
**Extra blocks:** `services` (one row per service), `links` titled "Remote access"

---

## automation / script / tool
Scripts, bots, CLI tools, integrations, Claude skills.

**Intake**
- What triggers it (schedule, event, manual) and what it produces
- Where it runs (your machine, server, GitHub Actions, cloud function)
- Which accounts/APIs it touches and what permissions it needs

**Bare minimum**
- Code in a repo with a README: what it does, how to run, config needed
- Secrets in env settings, never in code
- Safe to run twice (idempotent) or guarded against it
- Failures are reported somewhere you will see
- A dry-run or test mode

**Best practice**
- Logs kept for a while; pinned dependency versions
- A scheduled health check or "last success" record in the hub

**Records:** Runs on, Trigger/schedule, APIs used, Secret location, Last success

---

## general
For anything that fits no template (writing, research, events, learning, hardware builds).

**Intake**
- Goal and what "done" looks like; deadline
- Who else is involved
- Tools, files and accounts it needs; budget

**Bare minimum:** the universal minimum in SKILL.md, plus a deadline or review date.
**Records:** Deadline, Where files live, Budget, People involved
