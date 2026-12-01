# mathuverse.dev

Personal portfolio of Mathu, a software engineer in Montréal: a single-file 3D site with a scroll-driven particle background and project cards that will link to live demos.

**Live:** https://mathuverse.dev

## What it is

- One static `index.html`: no framework, no build step.
- [three.js](https://threejs.org/) **r147 (0.147.0)**, loaded from jsDelivr and pinned on purpose: the site uses the `examples/js` post-processing scripts (`EffectComposer`, `UnrealBloomPass`, …), which later releases removed.
- Particle background that morphs between sections, wireframe objects on each project card, custom cursor, magnetic buttons, typed terminal line, and a project dialog.
- Respects `prefers-reduced-motion`: animations are replaced with static fallbacks.

## Run locally

Any static file server works:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy

Hosted on Vercel (Hobby plan) as a static site, through Vercel's GitHub integration. `vercel.json` turns off framework detection and the build step and adds a few security headers. Every push to `main` deploys to production; other branches and pull requests get preview URLs.

DNS for `mathuverse.dev` is on Cloudflare. The apex and `www` point to Vercel as **DNS only** records. Every other subdomain (`*.mathuverse.dev`) goes through a Cloudflare Tunnel to the self-hosted demo server.

## Editing projects

Projects are the `PROJECTS` array near the top of the `<script>` in `index.html`. Each entry has a title, category, one-sentence summary, tags and two or three short facts.

## Roadmap

- "Launch live demo" in the project dialog: wakes a sleeping container on the home demo server, shows a boot log while it polls `/health`, then embeds the demo.
- Video demos for projects that can't run publicly.

## Licence

[MIT](LICENSE)
