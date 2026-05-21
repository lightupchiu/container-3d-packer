# Container 3D Packer · 貨櫃 3D 裝箱計算器

A single-file, zero-build static web app for planning how cargo fits into a
shipping container, with a live 3D view, weight/stacking constraints, and
center-of-gravity checking against the **IMO/ILO/UNECE CTU Code**.

![status](https://img.shields.io/badge/build-none%20(static)-brightgreen)

## Features

- **3D bin packing** — Maximal-Space heuristic + First-Fit Decreasing, axis-aligned placement.
- **Container presets** — 20ft GP / HC, 40ft GP / HC, 45ft HC, plus fully custom dimensions, door opening and payload limit.
- **Per-item constraints** — size, quantity, weight, allowed rotation, "must be on the floor" (heavy items), "nothing on top" (fragile / precision).
- **Stacking rules** — no heavy-on-light, gravity support (no floating boxes).
- **Center of gravity** — weighted CoG with longitudinal ±5% / ±10% limits per CTU Code Annex 7 §3.1.4; transverse "near centreline" and vertical "below half height" as practical guidance. 60/40 distribution check included.
- **CoG-optimised loading** — packs tight, then rigid-translates the whole load so its mass centre aligns with the container centre.
- **Door-clearance check** — warns when an item cannot pass the door opening in any orientation.
- **3D visualisation** — orbit / zoom / pan, CoG marker, container centre reference, ±5% longitudinal band.

> Units: cm / kg. The only external dependency is `three.js`, loaded from a CDN at runtime — there is **no build step**.

## Limitations (read before relying on it)

- Heuristic, not a global optimum: it returns one valid arrangement, not the theoretical maximum.
- Support is a 60%-base-contact geometric approximation; it does **not** compute structural load (kg/m²) or floor point-load limits.
- The weight rule compares total piece weight, not contact pressure.
- CoG is a static weighted centroid — it does **not** verify truck axle-load distribution or the dynamic-acceleration lashing balance (CTU Code chapter 5).
- Container preset dimensions are typical values; confirm against your actual container/CSC plate and carrier/road limits.

## Run locally

It's a static file. Either open `index.html` directly, or serve it:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy

### Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: container 3D packer"
git branch -M main
# create an EMPTY repo on github.com first (no README/license), then:
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### Deploy to Cloudflare Pages (Git integration — recommended)

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Authorise GitHub and select this repository.
3. Build settings:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
4. **Save and Deploy**. Future `git push` to `main` auto-deploys.

### Or deploy via CLI (Wrangler)

```bash
npm install -g wrangler
wrangler login                 # opens a browser to authorise your Cloudflare account
wrangler pages deploy . --project-name=container-3d-packer
```

## License

MIT — see [LICENSE](LICENSE).
