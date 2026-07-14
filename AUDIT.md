# Realm Assets — Deep Repository Audit (2026-07-14)

Read-only audit; nothing has been changed. Findings are grouped by severity/theme, with the observed evidence for each. Multiple passes were made: repo structure, git history, duplicate detection, image analysis (dimensions, formats, embedded metadata), and naming/organization review.

---

## 1. Big picture

- **This repository contains no game code — only images.** 132 files: 122 PNG, 7 WebP, 3 JPG, plus `README.md` and `AGENTS.md`. If the goal is an Android/iOS game, the app project (engine code, scenes, build config) lives elsewhere or doesn't exist yet. Nothing here blocks or enables an iOS build by itself — this is a content library.
- **Repo weight: ~748 MB total, ~361 MB working tree, ~387 MB of git history.** That is very heavy for what it is, and every clone pays the full cost. See §3 and §4.
- `README.md` contains only the repo name. There is no documentation of what the folders mean, how assets are consumed (the `AGENTS.md` implies a "public Realm website" hotlinks them), asset pipeline, or licensing.
- No `LICENSE` file. If these assets are served publicly from GitHub, they are technically "all rights reserved" but freely scrapeable; worth an explicit statement either way.
- No `.gitattributes`, no Git LFS. A binary-only repo of this size is the textbook case for LFS (or a CDN/bucket instead of git entirely).

## 2. Possible IP / content-policy risk (worth deciding on before any store submission)

- Names and imagery lean heavily on Final Fantasy VII: `maps/midgar-*`, `logos/shinra-gunmetal-logo.png`, `ui/ShinraLogoNew.png`, sector naming (Sector 0–7, upper/lower plate), `npc/npc-sephiroth-raiku-hero.png`, `reference/shinra-tower-info-shots.png`. "Midgar", "Shinra", and "Sephiroth" are Square Enix trademarks/characters. Apple and Google both reject or take down apps over this, and it's a legal exposure independent of the stores. If the game is ever to ship, these should be renamed/redesigned; noting it now because it's cheaper to fix before more content references them.
- `npc/Ayame.png`, `oracle/personnel/portraits/portrait-ayame-*`: fine if original, but same review applies to any character adapted from existing franchises.

## 3. Git history hygiene

- **Deleted files are still fully recoverable from history.** Commit `9b8b423` ("Remove historic character scans from public assets") deleted `oracle/legacy/*` (ayla, chaz-asheline, drakath-amaranth, enishi, kyra, pernos-kail, sabrine, tamashii-deathshade) and `locations/cerium-plan.png`, but the blobs remain in the pack and anyone with repo access can restore them (`git show 9b8b423^:oracle/legacy/ayla.jpg`). If those were removed for privacy, permission, or scan-of-real-artwork reasons, a history rewrite (`git filter-repo`) + force-push is required to actually remove them.
- The 387 MB pack also carries superseded blobs: four deleted train-station renders (~22 MB), the double-extension `*.png.png` rename churn, `pellafinch_npc.png`, `srxgatewayintake.png`, and the removed/re-added `dragonskeep-gala.png`. A one-time history rewrite would roughly halve clone size.
- Early history shows files committed to repo root and then moved (`Rename Laguna-rios.png to npc/…` etc.) — harmless, but it doubled several blobs in the pack.
- Commit messages are decent and descriptive; no issue there.

## 4. Asset size & format (biggest practical improvement)

- Average PNG is ~3 MB; the largest (`maps/midgar-overhead.png`) is 6.1 MB at only 2048×2048. These are AI-generated photographic/painterly images, which PNG compresses very poorly. The 7 files already in `archive/` are WebP and average ~260 KB — a ~90%+ reduction on comparable content.
- Converting the 122 PNGs to WebP (quality ~85) or AVIF would likely shrink the working tree from ~360 MB to ~30–40 MB with no visible loss, dramatically improving website load times and any future in-app bundle size. (Mobile app stores also care: Apple cellular-download limit is 200 MB uncompressed sensitivity, and Google Play base APK/AAB limits make a 360 MB raw asset set unshippable without conversion or on-demand delivery anyway.)
- **36 PNGs carry embedded metadata**: `tEXt` chunks with author name ("Heartless N3ko"), creation timestamps, the full AI generation prompt in a `Description` field, and Adobe XMP blocks. Example: `locations/dorm_bar_cafe.png` embeds the entire prompt text. If you don't want prompts/authorship leaking publicly, strip these (`exiftool -all=` or during WebP conversion, which drops them by default).
- Dimensions are inconsistent per category: NPC portraits appear at 1024×1536, 1122×1402, 1536×1024, 2048×2048, etc. For a game, standardizing per asset class (e.g., all portraits 1024×1536) simplifies UI layout.

## 5. Exact duplicates

Two byte-identical pairs waste space and invite drift:

- `locations/location-sector0-memorial-zoey.png` == `locations/sector-0-memorial-zoey.png`
- `main-npcs-portaits/Alexander-Raiku.png` == `npc/npc-alexander-raiku.png`

Pick one canonical path each; if the website already links both, add a redirect or keep one and update links.

## 6. Naming & organization inconsistencies

- **Folder typo:** `main-npcs-portaits` → should be `main-npcs-portraits`. It also contains exactly one file, which duplicates one in `npc/` — the folder could likely be deleted.
- **Filename typos:** `maps/map-of-country-terrotories..png` (typo "terrotories" **and** a double dot before the extension), `maps/midgar-map-erorr.png` ("erorr" — also, does an image named "map-error" belong in the repo at all?), `reference/midgar-infascture-stats.png` ("infascture" → "infrastructure"), `locations/sector-5-residental-area.png` ("residental" → "residential").
- **Mixed case conventions:** mostly kebab-case lowercase, but `npc/` mixes `Ayame.png`, `Captain-Rho-Vantor.png`, `Dorian-hale.png` (inconsistent capitalization mid-name), `kael_arcturus.png` and `civilian_boy.png` (snake_case), `random-npc4.png` vs `random_npc2.png`. `logos/SRX-Logo-New.png` vs `srx-aria-logo.png`. `ui/ShinraLogoNew.png` is PascalCase with no separators. If the website hardcodes URLs, renames are breaking changes — do them once, deliberately, with a link sweep.
- **Overlapping category folders:** `logos/` vs `ui/` vs `institutions/` all hold logos (`institutions/` holds a single JPG). `reference/` vs `archive/` vs `oracle/` overlap conceptually (lore documents). Consider consolidating and documenting the taxonomy in the README.
- `oracle/notices/` holds a single file; `oracle/grand-library-seed/` numbering (`01-…10-`) is a nice pattern the other folders could adopt.
- `contact-sheet.jpg` appears in both `oracle/grand-library-seed/` and `oracle/historical/` — same name, different content; fine, but easy to confuse.

## 7. Process / meta

- `AGENTS.md` codifies a "push before publishing website code" rule — good — but references a website repo that isn't identified anywhere. Add a pointer to the consuming site (repo/URL) in the README so future sessions know what a rename will break.
- `main` and the working tree are clean; no stray uncommitted files, no `.DS_Store`/thumbnail litter. Good.
- No CI, which is fine for an asset repo, but a tiny GitHub Action that rejects files >2 MB or non-WebP additions would prevent the size problem from regrowing after a cleanup.

## 8. On the iOS-store blocker (context, not a repo finding)

The parked reason — "no way to make a version I can submit to the iOS store" — isn't caused by anything in this repo, but for planning: an iOS submission requires an Apple Developer account ($99/yr) and an Xcode build, which needs macOS. Realistic paths without owning a Mac: cross-platform engines with cloud build services (Godot/Unity/Flutter + Codemagic, Unity Cloud Build, EAS if Expo/React Native), a cheap used Mac mini, or a rented cloud Mac (MacStadium, AWS EC2 Mac). None of that changes what should happen here: the asset library needs the size/format/naming cleanup above before it's bundle-able into any mobile app.

---

## Suggested order of operations (when un-parked)

1. Decide on the Square Enix–derived names/logos (§2) — everything else builds on the content.
2. Strip embedded prompt/author metadata (§4) if it shouldn't be public.
3. Convert PNGs → WebP, fix typos/duplicates/naming in one sweep, update website links.
4. Rewrite history once (`git filter-repo`) to drop deleted/superseded blobs and the pre-conversion PNGs; adopt LFS or an object store for anything that must stay large.
5. Write a real README (taxonomy, consumer site, license, contribution rules) and add the size-limit CI check.
