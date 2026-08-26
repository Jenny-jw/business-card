# Digital business card QR — completion roadmap

Status: for discussion. **Do not implement the next phase until it is approved.** Source of truth: [SPEC.en.md](./SPEC.en.md) (Chinese spec: [SPEC.md](./SPEC.md)). Chinese roadmap: [ROADMAP.md](./ROADMAP.md).

Scope A only. No login, database, tracking, vCard, or wallet cards.

---

## How to use this

1. You review this roadmap.
2. We discuss changes to phases, order, or done-when checks.
3. Implementation of a phase starts only after you say that phase is OK to build.
4. If the spec and the roadmap disagree, update the spec first, then the roadmap.

---

## Current slice (already built)

A first version runs and covers the main flow in spec §3 and §6:

| Item                                                         | Status                                                   |
| ------------------------------------------------------------ | -------------------------------------------------------- |
| Presenter `/` (QR, mini preview, zh/en toggle)               | Done                                                     |
| Card page `/card` (preview + PNG download, no auto-download) | Done                                                     |
| Static export (`output: "export"`)                           | Configured                                               |
| Card data in `src/data/card.ts`                              | Still placeholders                                       |
| Chinese LXGW WenKai TC                                       | Loaded via `next/font/google` at build, then self-hosted |
| English Seraphine Serif                                      | **Not done**; Instrument Serif stand-in                  |
| Public HTTPS deploy + phone-to-screen scan                   | **Not done**                                             |
| Owner offline cache (service worker)                         | File exists, production-only register, not device-tested |
| Git remote → GitHub                                          | In progress on your machine; separate from product ship  |

Spec §12 is only partly met in local/preview. Real identity, a public origin, and “their phone scans your screen” are still missing.

---

## Phase map

| Phase | Name                          | Needs your decisions first | Depends on       |
| ----- | ----------------------------- | -------------------------- | ---------------- |
| R0    | Close open decisions          | Yes                        | —                |
| R1    | Real card data                | Yes (copy)                 | R0               |
| R2    | Font license and self-hosting | Yes (A or B)               | R0               |
| R3    | Visual and PNG quality        | Layout optional            | R1, R2 preferred |
| R4    | QR and production URL         | Yes (where it is hosted)   | R1               |
| R5    | States, layout, privacy       | No                         | R3, R4           |
| R6    | Offline cache (owner)         | No                         | R5               |
| R7    | Deploy on HTTPS               | Yes (host)                 | R4, R5           |
| R8    | Device acceptance (spec §12)  | You test                   | R7               |
| R9    | Docs and GitHub as source     | No                         | R8               |

Do not start R7 before R0/R1: a scan would still show placeholders or a `localhost` QR.

---

## R0 — Close open decisions

**Goal:** Later phases do not guess.

Confirm in discussion:

1. Chinese name and English name
2. Email, LinkedIn, GitHub to print (spec does not treat `jennywei0102@gmail.com` as card data)
3. Download `slug` (e.g. `jenny-wei` → `jenny-wei-card-zh.png`)
4. Fonts: licensed Seraphine Serif file (option A), or keep Instrument Serif (option B)
5. Any layout or copy changes
6. Where the static site lives (GitHub Pages, Cloudflare Pages, other; custom domain or not)
7. Which git remote is canonical (GitHub `Jenny-jw/business-card` vs Cursor Origin)

**Done when:** Those answers are written down (update SPEC §4.2, §8.2, §14). No feature code in this phase.

---

## R1 — Real card data

**Do:** Edit `src/data/card.ts`; document title and “whose card this is” follow; remove or quiet the placeholder note.

**Done when:** Preview and PNG show your real name and links; links work and have no extra tracking query strings.

---

## R2 — Font license and self-hosting

Spec §8.

- Chinese: font files in the repo + `next/font/local` (no Google Fonts CDN at runtime; no Google at build either).
- English: A embeds your licensed file (no redistribution beyond the license); B keeps Instrument Serif, documented as a stand-in in SPEC/README.

**Done when:** Preview and downloaded PNG use the chosen faces; no unauthorized commercial font in git.

---

## R3 — Visual and PNG quality

Spec §6, §7.

- Card stays 5:3, background `#ffe6e8`, text `#2e2e2e`
- Export about 1800×1080, opaque, **card DOM only** (no heading, toggle, or button)
- Download control busy while working; retry on failure; never auto-download

**Done when:** Each language saves a clean PNG named `{slug}-card-zh.png` / `{slug}-card-en.png`.

---

## R4 — QR and production URL

Spec §5.

- QR encodes `https://production-host/card?lang=zh|en`
- Local preview may use the current origin; production must be an HTTPS absolute URL (add `publicOrigin` if needed so the QR is not `localhost`)
- Error correction M, dark modules on light, quiet zone
- On QR failure, show a copyable card URL
- Missing `lang`: `zh*` browser language → Chinese, else English

**Done when:** After deploy, another phone scanning the on-screen QR opens the **card** page, not the presenter.

---

## R5 — States, layout, privacy

Spec §3.3, §10.

- Fonts loading must not block preview
- Phone portrait: card scales, primary button full width; desktop card large enough to read
- No analytics, ads, heatmaps, tracking params, or cookies for who scanned

**Done when:** Spec “out of scope” and privacy sections have been checked once against the running site.

---

## R6 — Offline cache (owner)

Spec §9. Only: after **you** have opened the presenter, a flaky network should still show QR and mini preview. Their first scan still needs network.

**Done when:** DevTools offline still shows the presenter; we do not claim they can get the file with zero network on first scan.

---

## R7 — Deploy on HTTPS

Spec §11, §10.

- `npm run build` static output
- Host chosen in R0, HTTPS
- Presenter and card page both reachable on the public URL

**Done when:** A phone on cellular (not your computer’s localhost) can open the card page.

---

## R8 — Device acceptance

Spec §12. Prefer two phones:

1. Presenter shows a scannable QR and whose card it is
2. Scan → preview first, no auto-download
3. zh/en toggle; preview and PNG match
4. Opening the card URL on desktop is the same flow
5. Works in portrait and on desktop
6. No tracking, login, or auto-download

**Done when:** All items are checked, or leftover limits are written down (e.g. one camera focuses slowly).

---

## R9 — Docs and GitHub as source

- README and SPEC status set to shipped, or remaining limits listed
- Chinese and English specs stay in sync after new decisions
- Git remote matches GitHub; later content changes = edit file and redeploy

**Done when:** Someone who only reads the README knows what this is, how to run it, and how to put their own card in.

---

## Explicitly not on the roadmap

Same as spec §13: auto-save, vCard, wallets, login/admin/multi-person, scan analytics, extra fields, unlicensed Seraphine.

---

## Questions for discussion

1. Should the phase order change?
2. Anything missing from the R0 decision list?
3. Which host do you prefer for deploy?
4. Any phase you want first, or never?
