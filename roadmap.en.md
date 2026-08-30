# Digital business card QR — completion roadmap

Status: decisions partially closed. **Product code is not implemented yet.** Do not start feature work until remaining items in SPEC §16 are answered (or you say to use the recommended defaults).

Source of truth: [SPEC.md](./SPEC.md). If this file and the spec disagree, update the spec first, then this roadmap.

Scope A only. No login, database, tracking, vCard, or wallet cards.

---

## How to use this

1. You review this roadmap.
2. We discuss leftover §16 items.
3. Implementation of a phase starts only after you say that phase is OK to build.
4. If the spec and the roadmap disagree, update the spec first, then the roadmap.

---

## Current slice (not implemented)

The repo is still the Next.js scaffold. Nothing in spec §3 / §6 exists in code yet.

| Item | Status |
| --- | --- |
| Presenter `/` (QR, mini preview, zh/en toggle) | **Not implemented** |
| Card page `/card` (image preview + PNG download, no auto-download) | **Not implemented** |
| Static export (`output: "export"`) | **Not configured** |
| Card data in `src/data/card.ts` | **File does not exist** (copy is decided in SPEC §4.2) |
| Chinese LXGW WenKai TC | **Not implemented** (subset vs full file: SPEC §16.2) |
| English Ubuntu (Dalton Maag) | **Not implemented** |
| `publicOrigin` for QR | **Not implemented** |
| Public HTTPS deploy (GitHub Pages trial) | **Not done** (URL shape: SPEC §16.1) |
| Owner offline cache (service worker) | **Not implemented; not a ship condition** |
| Git remote | GitHub `Jenny-jw/business-card` is the origin in this environment |

Spec §12 is not met. There is no running card flow to scan.

---

## Phase map

Order is now a single line: close decisions → real data + fonts → one deployable main flow → HTTPS → device test. Visual polish comes after the first public scan works. Service worker is optional after that.

| Phase | Name | Needs your decisions first | Depends on |
| --- | --- | --- | --- |
| R0 | Close open decisions | Yes (§16 leftovers) | — |
| R1 | Real card data + fonts | §16.2 for Chinese packing | R0 |
| R2 | Deployable main flow | §16.1 for `basePath` / `publicOrigin` | R1 |
| R3 | HTTPS on GitHub Pages | Confirm A or B in §16.1 | R2 |
| R4 | Device acceptance (spec §12) | You test; §16.3 can wait until here | R3 |
| R5 | Visual polish | Optional | R4 |
| R6 | Service worker (optional) | Decide after R4 | R4 |
| R7 | Docs | No | R4 |

Do not start R3 with placeholder names or a `localhost` QR. `publicOrigin` is required before a real phone scan.

---

## R0 — Close open decisions

**Goal:** Later phases do not guess.

Already written into SPEC (do not re-ask):

1. Names: 珍妮 / Jenny Wei
2. Print `jennywei0102@gmail.com`, LinkedIn and GitHub as in SPEC §4.2
3. Download slug `businessCard-Jenny` → `businessCard-Jenny-card-zh.png` / `businessCard-Jenny-card-en.png`
4. English face: Ubuntu (Dalton Maag) from Google Fonts, self-hosted at runtime — not Seraphine
5. No job title, company, or phone; PNG only, no vCard
6. Download failure → open image / system share; preview is a real image (long-press to save)
7. QR encodes `publicOrigin` + optional `basePath`, not localhost
8. Hosting intent: try GitHub Pages
9. Phase order: this file
10. Service worker is not a ship condition

Still open (SPEC §16) — explain-then-decide, no feature code until you answer or accept defaults:

1. GitHub Pages URL shape: **A** project site (`…github.io/business-card/…`) vs **B** user-site root (`…github.io/card`)
2. Chinese font: subset of used glyphs vs full file
3. LINE in-app browser: extra “open in the system browser” hint, or wait until R4

**Done when:** Those three answers are in SPEC §16 (or you say “use the recommended defaults: A, subset, decide LINE at R4”). No feature code in this phase.

---

## R1 — Real card data + fonts

Spec §4, §8.

- Add `src/data/card.ts` with the confirmed profile and `downloadSlug`.
- Document title and “whose card this is” follow that file.
- English: Ubuntu via `next/font`, self-hosted in the static build (no Google Fonts CDN at runtime).
- Chinese: LXGW WenKai TC, self-hosted. Packing (subset vs full) follows the R0 answer.
- Do not commit Seraphine or any unlicensed commercial font.

**Done when:** The data file is the single source for names, email, links, and download filenames; chosen faces are in the project without a runtime font CDN.

---

## R2 — Deployable main flow

Spec §3, §5, §6, §10. One slice that can be exported and hosted. This is the first feature phase.

Include, in the same slice:

- Presenter `/` and card `/card` (plus `basePath` if R0 picked Pages option A)
- QR encodes `publicOrigin` + `basePath` + `/card?lang=zh|en` (never localhost once `publicOrigin` is set)
- Error correction M, dark modules on light, quiet zone; on QR failure, a copyable card URL
- Missing `lang`: `zh*` browser language → Chinese, else English
- Card preview is a real image; contact links sit **outside** the image
- Primary download; on failure, open image / system share; never auto-download
- Static `output: "export"`
- No analytics, ads, heatmaps, tracking params, or cookies
- Fixed light-pink palette; no automatic dark mode

Visual micro-tuning (spacing, type scale) can stay rough. That is R5.

**Done when:** `npm run build` produces static files that implement the scan → preview → save flow locally, and the QR string is the future public card URL.

---

## R3 — HTTPS on GitHub Pages

Spec §11, §10.

- Host the R2 output on GitHub Pages (option from R0)
- HTTPS
- Set `publicOrigin` (and `basePath` if needed) to the live URL
- Presenter and card page both reachable on that URL

**Done when:** A phone on cellular (not your computer’s localhost) can open the card page from the on-screen QR.

---

## R4 — Device acceptance

Spec §12. Test on **iPhone and Android**, not one brand only:

1. Presenter shows a scannable QR (production URL) and whose card it is
2. Scan → preview first, no auto-download
3. Preview is a real image; long-press can save
4. zh/en toggle; preview and PNG match
5. Primary download works, or the open-image / share fallback works
6. Opening the card URL on desktop is the same flow
7. Works in portrait and on desktop
8. No tracking, login, auto-download, or vCard

LINE in-app browser (SPEC §16.3) can be decided here if it was deferred.

**Done when:** All items are checked, or leftover limits are written down (e.g. one camera focuses slowly).

---

## R5 — Visual polish

After the first public scan works.

- 5:3, `#ffe6e8`, `#2e2e2e`
- Export about 1800×1080, opaque, card art only
- Portrait: card scales, primary button full width; desktop card large enough to read
- Spacing, type size, and preview quality passes

**Done when:** Both language PNGs look like a physical card you are willing to hand over.

---

## R6 — Service worker (optional, not a ship gate)

Spec §9. Decide **after R4**. Only if you still want it: after **you** have opened the presenter, a flaky network should still show QR and mini preview. Their first scan still needs network.

**Done when (if built):** DevTools offline still shows the presenter; we do not claim they can get the file with zero network on first scan.

**Done when (if skipped):** SPEC/README say it was deferred or declined.

---

## R7 — Docs

- README and SPEC status set to shipped, or remaining limits listed
- This roadmap stays aligned with SPEC after new decisions
- Later content changes = edit `card.ts` and redeploy

**Done when:** Someone who only reads the README knows what this is, how to run it locally, and that this is Jenny’s single card (edit the data file to change copy).

---

## Explicitly not on the roadmap

Same as spec §13: auto-save, vCard, wallets, login/admin/multi-person, scan analytics, extra fields, unlicensed Seraphine. Service worker is not required to ship.

---

## Questions still open

Answer in discussion, then we write them into SPEC §16 and start R1/R2:

1. GitHub Pages: **A** (`https://jenny-jw.github.io/business-card/…`) to try quickly, or **B** root on `https://jenny-jw.github.io/…`?
2. Chinese font: subset of used characters (faster first scan) or full file?
3. LINE in-app: add “open in Safari / system browser” now, or wait until R4?
