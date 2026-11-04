# Blog navigation: review of the pill bar and three alternatives

**Ticket:** #2 — Review blog site: rethink the pill navigation
**Status:** proposal for a decision. No site code changed.
**Date:** 2026-11-03
**Scope reviewed:** `src/pages/blog/index.astro`, `src/pages/blog/[slug].astro`, `src/components/blog/*`, `src/lib/posts.ts`, `src/styles/global.css`, and `src/components/CaseStudies.astro` for comparison.

---

## 1. What the pill navigation actually is

### Where it lives

`src/pages/blog/index.astro:24-27`, inside the page header, directly under the dek and the "In depth / ELI5" explainer line:

```astro
<div class="blog-tags" role="toolbar" aria-label="Filter by topic" data-tags>
  <button class="filter is-on" data-tag="all" aria-pressed="true">All</button>
  {tags.map((t) => <button class="filter" data-tag={t} aria-pressed="false">{t}</button>)}
</div>
```

The tag list is derived at build time from every tag on every published post (`index.astro:12`):

```ts
const tags = [...new Set(posts.flatMap((p) => p.data.tags))].sort();
```

### What it filters

Nothing is fetched or routed. The inline script (`index.astro:110-127`) toggles the `hidden` attribute on each `[data-post]` element — which is both the featured post's `<a class="feat">` and every `<li>` in the card grid — and mirrors the choice into `location.hash` via `history.replaceState`. Single-select only: picking a tag clears the previous one. `.filter.is-on` inverts the pill (`background: var(--text); color: var(--ink)`).

Related surface: each post's hero tags (`[slug].astro:120`) are `<a class="chip" href={`/blog/#${encodeURIComponent(t)}`}>` — they link *back* to the index hash, and `index.astro:125-126` reads that hash on load to pre-apply the filter.

### How many pills

Counted from the 18 posts in `src/content/blog/`:

| Measure | Value |
| --- | --- |
| Published posts | 18 |
| Pills rendered | **39** (`All` + 38 unique tags) |
| Total tag assignments | 63 (≈3.5 tags/post) |
| Tags matching exactly **one** post | **27 of 38** (71%) |
| Longest label | `Forward Deployed` (16 chars) |
| Home page's equivalent control | **5** pills, hand-curated, with counts |

Tag frequency, in full:

```
Careers(6)  Forward Deployed(5)  LLMOps(4)  Philippines(4)  Engineering(3)
Governance(3)  How-to(3)  AI Engineering(2)  Pop Culture(2)  Production(2)  Security(2)
Anime(1) Claude(1) Claude Code(1) Coding Agents(1) Companion AI(1) Consulting(1)
Deployment(1) Design(1) DevOps(1) Freelancing(1) Generative AI(1) Hackathons(1)
Hiring(1) Local LLMs(1) Mentoring(1) Music(1) On-Device AI(1) Opinion(1)
Physical AI(1) Pitching(1) Prompting(1) Prototyping(1) Public Sector(1)
Robotics(1) Supabase(1) Vercel(1) Vibe Coding(1)
```

### How it behaves on mobile

`.blog-tags` is `display: flex; flex-wrap: wrap; gap: 8px` (`index.astro:81`). There is no scroll container, no overflow treatment, and no `@media` rule for it anywhere — so on a narrow screen it simply grows downward.

Arithmetic from the CSS at a 390px viewport (`--gutter` clamps to its 16px floor, leaving 358px usable; pills are 36px tall with 28px of horizontal padding and a 0.85rem label):

- average pill ≈ 93px wide, ≈101px with its gap → **~3.5 pills per row**
- 39 pills → **~11 rows → ~480px of filter buttons**

Stacked under `clamp(120px, 14vh, 150px)` of top padding, a three-to-four-line `clamp(3rem, …)` headline, the dek and the levels line, the first headline lands roughly 1,000–1,100px down the page. A phone reader scrolls past about one and a half screens of buttons to reach the first post.

*(These are computed from the stylesheet, not measured on a device — `node` and the dev server were not runnable in this sandbox. The orders of magnitude are what matter and they're robust to ±1 pill per row.)*

---

## 2. What's wrong with it

### Scanability — the control is larger than the content it controls

39 pills for 18 posts. Twenty-seven of those pills narrow the page to a *single* post, so most of the bar behaves as an obscure, alphabetically-sorted table of contents where every entry has one child. There are no counts, so `Anime` and `Careers` look equally weighty — the reader can't tell a 6-post spine from a one-off until they click. Alphabetical sorting scatters the real spine (`Careers`, `Forward Deployed`, `LLMOps`) among the noise (`Anime`, `Music`, `Supabase`).

The home page does this right and the blog is the outlier: `CaseStudies.astro:22-29` curates five filters by hand and prints `all.filter(x => x.m?.tags.includes(f)).length` inside each pill. Same `.filter` class, same `role="toolbar"`, opposite information design.

### Overflow — it can't converge

This is the structural problem, not a styling one. The pill count is a function of *vocabulary*, and the vocabulary grows faster than the archive: 38 unique tags over 18 posts with 27 singletons means each new post contributes roughly 1.5 new pills and 1 new card.

| Posts | Pills (projected) | Pill rows at 390px |
| --- | --- | --- |
| 18 (today) | 39 | ~11 |
| 40 | ~70 | ~20 |
| 100 | ~160 | ~46 |

No amount of restyling fixes that trajectory. Tightening padding or shrinking the font buys one doubling of the archive, once.

### Hierarchy — a real two-level taxonomy is flattened into one row

The content model already has two levels and the UI uses neither:

- **`kicker`** (`content.config.ts:21`) is a section label — `Forward Deployed`, `LLMOps`, `How-to`, `Careers`, `Pop Culture`, `Public Sector`. There are 13 across 18 posts, and they group cleanly into ~7 sections. It's rendered in `.card-meta .k` and the post hero, and it's emitted as `articleSection` in the BlogPosting JSON-LD (`[slug].astro:64`) — i.e. the site *tells search engines* it has sections but gives readers no way to browse one.
- **`tags`** are topics, 3–5 per post, long-tail by design.

The pill bar mixes `Pop Culture` (a section) with `Supabase` (an implementation detail) at identical visual weight. Meanwhile `featured` (2 posts carry it) is a third, invisible axis that interacts badly with filtering: see below.

### Mobile — the worst case of all four problems at once

~480px of buttons above the first headline, ~11 reflow rows, and the only way to dismiss them is to scroll. A phone reader who arrives from a shared link gets the filter bar as the page's primary content. There's no `<details>` disclosure, no horizontal scroller, no "show more", and no sticky affordance to return to.

### Accessibility — four distinct defects

1. **`role="toolbar"` without the keyboard behaviour it promises** (`index.astro:24`). The ARIA toolbar pattern expects one tab stop plus arrow-key navigation (roving tabindex). None is implemented, so a screen-reader user is told "toolbar" and reaches for arrow keys that do nothing, while a keyboard user tabs through **39 stops** before reaching the first post link. Either implement the pattern or drop the role. Same flaw exists on the case-study filter.
2. **No result announcement.** Filtering mutates `hidden` on up to 18 elements with no `aria-live` region and no visible count. Press `Careers` and, to a screen reader, nothing happened — the posts silently vanish from the accessibility tree.
3. **No-JS / failed-hydration dead end.** The pills are `<button>`s with no `href` fallback and the handler is page-inline. With JS off or broken, they are 39 focusable controls that do nothing. On a static Astro site with no interactivity requirement, that's a self-inflicted wound.
4. **Blank-page bug from an unknown hash.** `index.astro:125-126` applies *any* hash as a filter without validating it:
   ```ts
   const fromHash = decodeURIComponent(location.hash.slice(1));
   if (fromHash) apply(fromHash);
   ```
   `apply('main')` matches no pill — so **every** pill loses `is-on` (including `All`) and **every** post is hidden. The result is a header above an empty page with no active filter and no way to tell what happened. Two live triggers today:
   - `/blog/#main` — the global skip link (`Base.astro:98`) puts exactly this in the address bar; reload or share it and the blog is empty.
   - `/blog/#blog` — published in every post's JSON-LD as the `Blog` entity `@id` (`[slug].astro:67`).

   There is no empty state and no fallback to `All`.

### Secondary issues worth fixing whichever direction is chosen

- **The featured post gets filtered.** `featured` carries `data-post` (`index.astro:32`), so filtering can hide it and leave `<section class="wrap">` behind as an empty padded band. Conversely, if the one match *is* the featured post, the reader gets a giant hero and an empty grid below.
- **Hash namespace collision.** Tag filters and heading anchors share `location.hash`. `history.replaceState` on every pill click also means the browser Back button never returns to the previous filter — the control is stateful but not undoable.
- **No crawlable topic surface.** `Forward Deployed` is the site's commercial keyword and the spine of 5 posts. `/blog/#Forward%20Deployed` is not a page: no `<title>`, no description, no OG card, nothing in `sitemap-index.xml`. The post-page chips all point into this non-surface.
- **Dev/prod pill drift.** `getPosts()` includes drafts and scheduled posts in dev (`posts.ts:37`), so the pill list and tag counts differ between `npm run dev` and the deployed site — easy to design against the wrong vocabulary.

---

## 3. Three alternatives

All three stay inside the existing visual language: dark `--ink` ground, `--signal` mint accent, IBM Plex Mono for labels, Archivo display with `font-stretch` for headlines, `.eyebrow` rules, `.coord` corner coordinates, `.chip`, `.panel`, numbered sections.

---

### Option A — Curated sections as real pages, tags demoted to metadata

**Recommended.** Replace the auto-derived pill bar with a short, hand-curated rail of ~7 *sections* that are real routed pages. Tags stay visible on post pages and get their own archive pages, but stop being enumerated on the index.

Sections, mapped from the existing `kicker` values (no frontmatter changes needed — the mapping lives in one lib file):

| Section | Posts | From kickers |
| --- | --- | --- |
| Forward Deployed | 3 | Forward Deployed, Opinion |
| Production & LLMOps | 3 | LLMOps, Engineering, DevOps |
| Governance & Public Sector | 2 | Governance, Public Sector |
| AI Engineering | 2 | AI Engineering |
| How-to | 3 | How-to, Design |
| Careers | 3 | Careers, Hackathons |
| Pop Culture | 2 | Pop Culture |

**Blog index — desktop**

```
 ┌──────────────────────────────────────────────────────────────── § · field notes ──┐
 │ ── WRITING                                                                        │
 │                                                                                   │
 │ Field notes from production AI.                                                    │
 │ What actually happens when LLM systems meet real organisations…                    │
 │ In depth for engineers · ELI5 plain-English versions for everyone else             │
 │                                                                                   │
 │ ── SECTIONS ───────────────────────────────────────────────────────────────────    │
 │ All 18   Forward Deployed 3   Production & LLMOps 3   Governance 2   AI Eng 2      │
 │ How-to 3   Careers 3   Pop Culture 2                       All 38 topics →         │
 │ ───────────────────────────────────────────────────────────────────────────────    │
 │                                                                                   │
 │ ┌─────────────────────────┬───────────────────────────────────────────────────┐    │
 │ │   [ generative cover ]  │ LLMOPS · 15 JUL 2026 · 22 MIN · + ELI5            │    │
 │ │                         │ Model Drift: The Ticking Time Bomb…               │    │
 │ │                         │ Nine in ten models got measurably worse…          │    │
 │ │                         │ READ THE ESSAY →                                  │    │
 │ └─────────────────────────┴───────────────────────────────────────────────────┘    │
 │                                                                                   │
 │  [cover]        [cover]        [cover]                                            │
 │  POP CULTURE…   FORWARD DEP…   HOW-TO…                                            │
 └───────────────────────────────────────────────────────────────────────────────────┘
```

The rail is one or two lines of mono type with counts — closer to the `.eyebrow` / `.coord` register than to chips, so it reads as *structure* rather than as 39 competing buttons. Links, not buttons.

**Section page — `/blog/topic/forward-deployed/`**

```
 ← WRITING / SECTIONS
 ── SECTION 01 / 07
 Forward Deployed
 Three essays on carrying the product into the customer's world — and
 carrying the customer's world back.                              3 ESSAYS

 ADJACENT:  Careers 3 ·  Production & LLMOps 3 ·  Governance 2

 [cover]  FORWARD DEPLOYED · 27 OCT 2026 · 24 MIN · + ELI5
          The FDE Cookbook: Nine Recipes for Mixing Humans, AI…
 ───────────────────────────────────────────────────────────────────────
 [cover]  FORWARD DEPLOYED · 06 OCT 2026 · 26 MIN · + ELI5
          The Forward Deployed Engineer: Why Everyone Is Hiring One…
```

**Topic index — `/blog/topics/`** (the long tail, in the site's "datasheet" treatment, reusing the `SpecSheet` panel idiom)

```
 ┌─ TOPIC INDEX ───────────────────────────── 38 TOPICS / 18 ESSAYS ─┐
 │ SPINE      Careers ····················· 6                        │
 │            Forward Deployed ············ 5                        │
 │            LLMOps ····················· 4   Philippines ······ 4  │
 │            Engineering ················ 3   Governance ······· 3  │
 │            How-to ····················· 3                        │
 │ ─────────────────────────────────────────────────────────────────  │
 │ MENTIONED  AI Engineering 2 · Pop Culture 2 · Production 2 ·      │
 │            Security 2 · Anime · Claude · Claude Code ·            │
 │            Coding Agents · Companion AI · Consulting · …          │
 └───────────────────────────────────────────────────────────────────┘
```

**Mobile**

```
 ── WRITING
 Field notes from
 production AI.
 What actually happens when…

 ┌───────────────────────────────┐
 │ BROWSE  All 18 essays      ▾  │   ← one 44px <details> row
 └───────────────────────────────┘

 [cover]
 LLMOPS · 15 JUL · 22 MIN
 Model Drift: The Ticking…
```

Open, it's a 7-row list of sections plus "All 38 topics →". **One 44px row replaces ~480px of pills**, and the first headline sits above the fold.

**How it scales.** Sections are a curated constant — 7 today, maybe 9 at 100 posts, because they describe the *beats you write on*, not the words you used. The long tail moves to `/blog/topics/`, where a list of 160 topic names is appropriate and cheap. Per-section pages get denser and more useful as posts accumulate, which is the opposite of the pill bar's trajectory.

**Trade-offs.**
- You maintain a mapping. Adding a post with a new `kicker` needs one line in `src/lib/topics.ts` — or it falls through to an `Other` bucket. That's a feature (it forces a decision about where a post belongs), but it is a recurring 10-second cost. A build-time assertion can make an unmapped kicker loud instead of silent.
- Section navigation is a page load rather than an instant client-side filter. On a static site served from a CDN this is a non-issue, but it is a change in feel. No view transitions are configured today; adding `ClientRouter` later would make it feel instant.
- Multi-tag intersection (`Careers` + `Philippines`) becomes impossible. Nothing in the current UI supports it either — it's single-select — so nothing is lost.
- 27 singleton tags would produce 27 thin pages if every tag is routed. Mitigation: only route tags with ≥2 posts (11 pages); render singletons as plain `.chip` text, or route them with `noindex`.

**Gains that come for free.** Crawlable, shareable, OG-carded topic URLs for the site's commercial keywords; `/blog/#main` and `/blog/#blog` stop producing blank pages because there's no hash filter left to misfire; everything works with JS off; keyboard tab stops on the index drop from 39 to ~8; the post-page chips finally point at real pages.

**Rough size.** Medium. 1 new lib file, 3 new routes, 1 extracted card component, 2 edited pages; ~350–400 lines net, most of it the extracted list component. Roughly half a day including copy for the section deks.

---

### Option B — Sticky topic rail + chronological ledger

Make the index a two-column layout that mirrors the post page's proven TOC pattern (`[slug].astro:125-134`, `220px minmax(0,1fr)`): a sticky left rail with sections and the top tags (with counts), and on the right the featured card followed by a dense chronological **ledger** of every post — mono date, kicker, title, reading time — instead of (or below) the card grid.

```
 ┌──────────────┬──────────────────────────────────────────────────────┐
 │ BROWSE       │  ┌──────────────┬────────────────────────────────┐   │
 │ ─────────────│  │ [ cover ]    │ LLMOPS · 15 JUL 2026 · 22 MIN  │   │
 │ All       18 │  │              │ Model Drift: The Ticking…      │   │
 │              │  └──────────────┴────────────────────────────────┘   │
 │ SECTIONS     │                                                      │
 │ Forward De 3 │  ── 2026 ─────────────────────────────── 18 ESSAYS   │
 │ Production 3 │  02 NOV  POP CULTURE   How Close Are We to B-Bots?   │
 │ Governance 2 │  27 OCT  FORWARD DEP   The FDE Cookbook              │
 │ AI Eng     2 │  15 OCT  POP CULTURE   Carole & Tuesday Saw It…      │
 │ How-to     3 │  14 OCT  HOW-TO        Deploying on a Budget         │
 │ Careers    3 │  06 OCT  FORWARD DEP   The Forward Deployed Engineer │
 │ Pop Cultr  2 │  28 SEP  CAREERS       Independent Contractor vs…    │
 │              │  20 SEP  PUBLIC SECT   AI in Public Service          │
 │ TOPICS       │  13 SEP  HOW-TO        Open-Weight LLMs on Windows   │
 │ Careers    6 │  05 SEP  CAREERS       Breaking Into AI              │
 │ Fwd Depl   5 │  29 AUG  DEVOPS        Productionizing with Git      │
 │ LLMOps     4 │  21 AUG  OPINION       Backward Deployed Engineering?│
 │ Philippin  4 │  14 AUG  AI ENG        ELI5, Intern or Caveman       │
 │ + 34 more →  │  06 AUG  GOVERNANCE    AI Governance That Ships      │
 │              │  …                                                   │
 └──────────────┴──────────────────────────────────────────────────────┘
```

Mobile: the rail collapses to the same `<details>` disclosure as Option A; the ledger becomes a single column of date + title rows.

**How it scales.** Very well for *reading the archive* — a ledger holds 100 posts in a scannable space that 100 cards never could, and it's how someone who has read you before finds the thing they half-remember. The rail still has to decide what to show, so it needs Option A's curation (or a `+ 34 more →` escape hatch, as sketched) to stay short.

**Trade-offs.**
- Biggest visual change of the three. It de-emphasises the generative `PostCover` art, which is one of the site's distinctive assets and currently carries the index. For a portfolio whose job is to look designed, trading covers for density is a real loss.
- A sticky rail needs a `max-height` + `overflow-y` treatment (the TOC already does this at `[slug].astro:252`) and it competes with the fixed 72px `.nav` plus the `.progress` bar for the top of the viewport.
- Doesn't by itself fix crawlability or the no-JS problem unless the rail links to real pages — which means doing Option A underneath it anyway.
- More CSS than A: a new layout, a new ledger component, year dividers.

**Rough size.** Medium-large: new two-column layout, a `PostLedger` component, year grouping, sticky + collapse behaviour, plus Option A's routes if the rail is to be real links. ~500+ lines; a full day.

---

### Option C — Search-first filter box with suggested topics

Drop the taxonomy from the UI almost entirely. One input that matches title, dek, kicker and tags, with a live result count, a handful of suggestion chips, and a proper empty state.

```
 ── WRITING
 Field notes from production AI.

 ┌──────────────────────────────────────────────────────────┐
 │  ⌕  Filter 18 essays — try "drift", "careers", "RAG"     │
 └──────────────────────────────────────────────────────────┘
 TRY   Forward Deployed · LLMOps · Careers · How-to · Pop Culture
                                              18 OF 18 ESSAYS

 [cover]        [cover]        [cover]
 POP CULTURE…   FORWARD DEP…   HOW-TO…

 ── when nothing matches ──────────────────────────────────
 No essays match "kubernetes".
 Clear the filter, or browse Forward Deployed · LLMOps · Careers
```

**How it scales.** Perfectly, in the sense that the UI's size is constant no matter how many posts or tags exist — the control is one input forever. It also searches *prose metadata*, so it finds "drift" or "quantized" where no tag exists.

**Trade-offs.**
- **Requires knowing what to type.** A search box is a terrible first-time browse affordance: a hiring manager landing from LinkedIn doesn't know your vocabulary. The five suggestion chips are doing all the real navigation work, which means you still need Option A's curated list — Option C is therefore an *addition* to a navigation design, not a replacement for one.
- JS-only by nature, and it adds the most client-side script of the three. Still no crawlable topic pages, still nothing in the sitemap.
- An input with a placeholder and no results is the easiest thing on the page to get wrong at 390px, and it invites expectations (fuzzy matching, highlighting, keyboard shortcuts) that are a lot of polish to meet.
- At 18 posts it's arguably solving a problem the reader doesn't have yet — `Ctrl+F` on a full chronological list does the same job.

**Rough size.** Small-medium on its own (one component, ~120–150 lines with debounce, count, empty state, and a `?q=` deep link), but it does not retire the taxonomy problem, so the honest size is "C plus whichever of A/B provides the browse layer."

---

## 4. Recommendation

**Option A — curated sections as real pages, tags demoted to metadata — with two pieces borrowed from B and C:**

1. the mobile `<details>` disclosure (B's collapse behaviour) so the index opens on a headline, not on navigation; and
2. the live result count and proper empty state (C's hygiene), applied to the section pages as a "N essays" line.

Why A over the others:

- **It fixes the cause, not the symptom.** B and C both make 39 pills less painful; only A removes the thing that grows without bound. A section list is a curated constant; a tag list is a function of vocabulary.
- **It's the pattern the site already uses and trusts.** Five curated filters with counts on the home page, `kicker` as a section label in the content model, `articleSection` already in the JSON-LD. A makes the UI agree with the data model instead of fighting it.
- **It converts a liability into an asset.** `Forward Deployed` is the commercial keyword this portfolio exists to rank for. Today it's a hash fragment. After A it's a page with a title, a dek, an OG card, a sitemap entry, and five essays on it.
- **It's the only option that works without JavaScript**, and it deletes the index's filter script entirely — which also deletes the `/blog/#main` blank-page bug rather than patching it.
- **It's incremental.** Sections ship first and are useful alone; tag pages and `/blog/topics/` can follow in a second pass.

Option B's ledger is a genuinely good idea that I'd revisit at ~40 posts, when the card grid gets long — it layers cleanly on top of A. Option C I'd hold until the archive is big enough that a reader can't see everything by scrolling.

### Implementation plan (for the follow-up ticket)

**New files**

| File | What it does |
| --- | --- |
| `src/lib/topics.ts` | `SECTIONS` (slug, label, dek, `kickers[]`), `sectionFor(post)`, `postsBySection()`, `tagCounts()`, `slugify()`. Single source of truth; throws at build time on an unmapped `kicker` so a new post can't silently fall out of navigation. |
| `src/components/blog/PostList.astro` | The card grid extracted from `index.astro:49-67` so the index, section pages and tag pages render posts identically. Keeps the `+ ELI5` / `Draft` / `Scheduled` badges and `PostCover` in one place. |
| `src/components/blog/SectionRail.astro` | The section links with counts. Desktop: inline mono rail. Mobile (`max-width: 760px`): `<details><summary>` disclosure. Links, no JS. |
| `src/pages/blog/topic/[topic].astro` | `getStaticPaths` from `SECTIONS` → 7 pages. Hero (eyebrow, title, dek, "N essays"), `PostList`, adjacent-sections row, `CollectionPage` JSON-LD. |
| `src/pages/blog/tag/[tag].astro` | Tag archives, **only for tags with ≥2 posts** (11 pages today) to avoid thin content. |
| `src/pages/blog/topics.astro` | Full topic index, `SpecSheet`-style panel: spine (≥3 posts) linked, long tail listed with counts. |

**Edited files**

| File | Change |
| --- | --- |
| `src/pages/blog/index.astro` | Delete `.blog-tags` (`:24-27`), the `.filter` styles (`:81-84`), `[data-post][hidden]` (`:105`) and the whole `<script>` (`:110-127`). Drop `data-post` / `data-tags-of` from the featured anchor and the grid `<li>`s. Insert `<SectionRail>`; swap the inline grid for `<PostList>`. Net: smaller file. |
| `src/pages/blog/[slug].astro` | `:120` — point hero chips at `/blog/tag/<slug>/` for routed tags, render unrouted singletons as `<span class="chip">`. Add a "More in **Forward Deployed** →" link near the pager, which currently only offers strictly newer/older. |
| `src/styles/blog.css` *or* `global.css` | Home the `.rail` / section-link styles next to `.chip`. The `.filter` class stays — the home page still uses it. |
| `astro.config.mjs` | Optional: extend the `lastmod` map (`:11-23`) so topic pages inherit their newest post's date; `@astrojs/sitemap` picks the routes up automatically either way. |

**Content decisions needed from you (the only blockers)**

1. The 7 section names and groupings in the table above — approve or redraw.
2. One short dek per section (~15 words) for the section pages' heroes and their meta descriptions.
3. Whether to route singleton tags at all (recommend: no, or `noindex`).
4. Whether `Philippines` (4 posts, cross-cutting — it spans Careers, Public Sector and Pop Culture) should be a section, a routed tag, or both.

**Verification**

`npm run build` → expect 7 `/blog/topic/*` pages + 11 `/blog/tag/*` pages + `/blog/topics/`. Then: `/blog/#main` and `/blog/#blog` render the full list (no blank page); the index has no filter script; tab through the index and count ~8 stops before the first post; at 390px the first headline is above the fold; every post-page chip resolves to a real page; `sitemap-index.xml` contains the new routes.

---

## 5. Noted, out of scope

Filed separately rather than folded into this change:

- `role="toolbar"` without roving-tabindex also affects the home page's case-study filter (`CaseStudies.astro:22`), which keeps its pills under this proposal — it needs either the keyboard pattern or the role removed, plus a result-count live region.
- `getPosts()` showing drafts in dev (`posts.ts:37`) makes dev navigation diverge from production; a dev-only "showing N unpublished" banner would make that visible.
