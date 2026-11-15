# Convito — Brand Guideline v1.0

> Undangan untuk acaramu yang paling berarti.

Status: **complete**. This file is the single source of truth for the brand. `archive/`
and `mobile-size-test.html` are evidence, not rules.

## 1. Name

**Convito** — from Italian/Latin _convivium_: a feast, the people gathered around one
table.

The name points at the gathering, not the paper. A _convivium_ is the table and the
people around it; the invitation is only how they get there. That keeps Convito aimed at
what a host is actually doing — bringing people together, not printing documents — and
it holds for a wedding, a birthday, an aqiqah, or a family reunion without ever sounding
like a wedding product.

## 2. Tagline

**Undangan untuk acaramu yang paling berarti.**

The event belongs to the host, so the tagline names the host's event rather than a moment
a guest could also claim. Sentence case, ends with a full stop, never an exclamation
mark. The tagline is used as written; it is not a place to attach page headlines or
keywords.

## 3. Logo system

### Files

| File                                  | Background | Use                                 |
| ------------------------------------- | ---------- | ----------------------------------- |
| `logo/convito-wordmark-arch.svg`      | Light      | Page headers ≥160 px, covers, print |
| `logo/convito-wordmark-small.svg`     | Light      | 96–160 px, heavier arch stroke      |
| `logo/convito-wordmark-arch-dark.svg` | Dark       | Footers, night-themed covers        |
| `logo/convito-mark.svg`               | Any        | Arch alone: watermark, tight spaces |
| `favicon.svg`                         | —          | Favicon, app icon, WhatsApp avatar  |

### Clear space and minimum size

- Clear space on all sides: the height of the capital "C" in the wordmark.
- Minimum wordmark width: 96 px on screen, 24 mm in print.
- Minimum icon size: 16 px, and only with the heavy stroke.

### Size system (verified in `mobile-size-test.html`)

| Situation                             | What to use                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| Landing page, invitation cover, print | Full lockup with arch, ≥160 px wide                                           |
| Site header, desktop and mobile       | Full lockup with arch, 110–140 px wide, **heavy-stroke arch** (small variant) |
| Footer, email header, small labels    | Full lockup at 110–160 px, or wordmark alone at 96–120 px                     |
| Below 96 px                           | Arch icon, no text                                                            |
| Favicon 32 px and 16 px               | Arch icon with stroke 3.5–5, never 2.5                                        |

Reason: at 120 px the 2.5 stroke arch fades into a smudge; at 96 px it disappears. Never
scale the primary file down without switching variants.

### Don'ts

- No drop shadows, gradients, outlines, bevels, or glow.
- Never place the arch beside the wordmark on screen — it sits above, centred. Print and email signatures are the only exception (next section).
- Never stretch, rotate, or re-proportion the arch (52 units wide against a 66 px
  wordmark).
- Never set the wordmark in another typeface.

### Print and email exception

In print (letterhead, invoice, invitation card back) and email signatures, the arch may
sit to the left of the wordmark, or be used alone as a seal. Conditions:

- Clear space between arch and wordmark is at least the arch's own width.
- The arch keeps its stroke weight and proportions; it is not shrunk relative to the type.
- It stays a single colour (brass or the material's ink).
- The exception never applies to the website, app, or any screen layout.

### Idea

The arch is a **serambi** — Indonesian for the porch or veranda where a host receives
guests, which is how an Indonesian invitation begins. It is the only graphic device in
the system. Fewer elements, more perceived value.

## 4. Colour

Palettes are named by role, not by mood, so a token means the same thing in code, design
files, and documentation. The names below are the contract; do not rename them per screen.

### Primary — brand surface

| Token      | Hex       | Use                              |
| ---------- | --------- | -------------------------------- |
| Paper      | `#FAF6EF` | Page background                  |
| Ink        | `#241C16` | Primary text                     |
| Terracotta | `#B07A5A` | Warm accent, tagline, links      |
| Olive      | `#6E7459` | Secondary labels, positive state |
| Brass      | `#C0A062` | Rules, the arch, fine accents    |

### Action — interactive

| Token     | Hex       | Use                          |
| --------- | --------- | ---------------------------- |
| Cream     | `#F2EFE6` | Section background           |
| Forest    | `#14342B` | Primary button, dark block   |
| Sage      | `#8FA58C` | Secondary action, muted text |
| Clay      | `#D8A47F` | Warm highlight               |
| Champagne | `#E8DCC8` | Text and icons on Forest     |

### Dark — invitation themes only

| Token     | Hex       | Use              |
| --------- | --------- | ---------------- |
| Night     | `#12100E` | Theme background |
| Champagne | `#E8DCC8` | Text             |
| Gold      | `#C8A96A` | Accents, arch    |
| Wine      | `#5E2A32` | Deep accent      |
| Forest    | `#14342B` | Panels           |

### Surface — dashboard UI

| Token    | Hex       | Use                 |
| -------- | --------- | ------------------- |
| White    | `#FFFFFF` | Cards, table rows   |
| Charcoal | `#1A1A1A` | Text                |
| Line     | `#E7E3DC` | Borders, dividers   |
| Forest   | `#14342B` | Accent              |
| Error    | `#B4442F` | Errors, destructive |

Hard rules: gold is never body text; at most one accent colour per screen; page
backgrounds are warm paper, not pure white, except inside the dashboard.

## 5. Typography

| Role                     | Family   | Weights | Free alternative                         |
| ------------------------ | -------- | ------- | ---------------------------------------- |
| Titles, invitation names | Fraunces | 300–500 | Playfair Display, Lora, Instrument Serif |
| UI, forms, tables        | Manrope  | 400–600 | Inter, DM Sans, Plus Jakarta Sans        |

Scale: H1 64/1.0 · H2 40/1.1 · H3 24/1.25 · body 18/1.6 · secondary 15/1.55 ·
label 11/1.2 with 0.18em tracking.

Serif is never used below 14 px. Numbers in guest tables use tabular figures.

## 6. Voice

- Warm, not sweet. "Undanganmu siap dibagikan." Not "Yeay, undanganmu jadi! 🎉"
- Calm, not stiff. Everyday words, not system words.
- Confident, not selling. No exclamation marks, no emoji, no urgency, no counters.
- Second person: "undanganmu", "tamu kamu" — never "Anda" outside legal pages.
- Short sentences. Buttons of three words or fewer.
- One concept, one word. The same thing keeps the same name on every screen,
  never a synonym.

**Forbidden words** (never ship in any string): `gratis` · `free` · `coba gratis` ·
`tanpa biaya` · `tanpa kartu kredit` · `unlimited` · `tanpa batas` · `selamanya` ·
`promo` · `diskon` · `trial` · `masa aktif` · `upgrade` · `paket` · `premium` ·
`berlangganan`.

### English voice

English product copy is a translation of the Indonesian source, never a second original.
It keeps the same temperature as the Indonesian:

- Second person "you" and "your": "Your invitation is ready to share."
- Same restraint: no exclamation marks, no emoji, no urgency, no invented counters.
- Sentence case for headlines, labels, and buttons; buttons of three words or fewer.
- Plain words over marketing words: "guest list", not "attendee management".

| Indonesian source             | English                            |
| ----------------------------- | ---------------------------------- |
| Undanganmu siap dibagikan.    | Your invitation is ready to share. |
| Buku tamu masih kosong.       | Your guest book is empty.          |
| Tamu ini sudah ada di daftar. | This guest is already on the list. |

## 7. Applications

- **Favicon:** `favicon.svg`, deep green rounded square, champagne arch.
- **Invitation cover:** deep green, gold arch, serif names, wide-tracked date.
- **Website header:** stacked lockup (L1) at 110–140 px with the heavy-stroke arch, on both
  desktop and mobile.
- **WhatsApp avatar:** arch icon, not the wordmark (illegible at 40 px).
- **OG image (later):** paper background, wordmark, tagline, 1200×630.

## 8. Revisions

-
