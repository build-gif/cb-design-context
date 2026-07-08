# Handoff: Member Home redesign (action-first + matchability states)

## Overview
Redesign of the member app **Home** (`/home`). Home moves from a passive dashboard of
sections to an **action-first** layout: a single prioritized "For you today" action
queue at the top, followed by lightweight discovery sections (Builders, Upcoming events).

The core product concept driving the design is **matchability**: the Crew matches
members to each other by **sector** and **what they're looking for**. Until a member
supplies those, the system cannot compute real matches — so Home has **two states**:

- **Not matchable** — Home focuses the member on completing the fields that enable
  matching. Builder matches are shown *locked* (never faked).
- **Matchable** — real matches appear; Demo Day leads the action queue.

## About the Design Files
`Home - Matchable States.html` in this bundle is a **design reference created in HTML/React
(via inline Babel)** — a prototype showing intended look and behavior, **not production
code to copy directly**. It renders both states side by side on a pan/zoom canvas for
comparison; in the product they are the *same screen* in two data-driven states.

The task is to **recreate this design in the existing member-app codebase** using its
established component library, tokens, and patterns. Do not ship the HTML.

## Fidelity
**High-fidelity.** Colors, typography, spacing, copy, and layout are final and should be
matched. Exact values are listed under Design Tokens. Where the codebase already has an
equivalent component (button, avatar, list row), prefer it and map these tokens onto it.

## Screens / Views

This is **one screen** (`/home`) rendered in two states based on `user.isMatchable`.

### Shared layout
- Two-column app shell: fixed **left sidebar 236px** + fluid content area.
- Content column: `padding: 30px 44px 44px`, `max-width: 760px` (content is left-aligned,
  not centered).
- Header block: mono eyebrow line (`Monday, 6 Jul · good morning, {firstName}`, 13px,
  `--cb-muted`) then H1 **"For you today"** (29px, weight 600, letter-spacing -0.026em).
- Section pattern (`SecHead`): mono uppercase label (11.5px, `--cb-subtle`, letter-spacing
  0.08em) on the left; optional underlined "See all →" link (13px, `--cb-muted`) on the right.

### Action queue ("For you today")
A single bordered card (`--cb-border-strong`, radius 14, white surface) containing
prioritized rows separated by `1px --cb-border` dividers. Row order is **priority order**.

Row anatomy: optional left media (44px avatar, or 58px date/count block), a body
(mono uppercase eyebrow → 15.5–16.5px semibold title → 13px muted reason line), and a
right-side action. **Action convention: evaluate-first** — rows use a low-commitment
text link **"View profile" / "View details" + chevron**, NOT a direct commit action like
"Request intro" or "Apply". Only the profile-completion prompt uses a filled dark button.

Rows used:
- **Demo Day row** — left = 58px amber date block showing **days-until-close** (live
  countdown, mono 22px number + "DAYS" label). Eyebrow "Demo Day · applications closing"
  (hot/amber). Title "Pitch to a curated room of investors". Reason "Fits your raise.
  Apply with your deck for the 29 Jul session." Right = "View details →". In the matchable
  state this row is the **hero** (`hero` prop adds a faint amber wash `rgba(217,119,6,0.045)`
  and sits first).
- **Intro row** (matchable only) — 44px avatar. Eyebrow "Intro · Climate match". Title
  "Meet Rafa Caetano — Enerzon". Reason "Building in Climate at pre-seed, like you. You
  both attended the last WEPOD." Right = "View profile →".
- **Profile-completion prompt** (not-matchable only) — see below.

### State 1 — Not matchable
Action queue contains: **profile-completion prompt** (first) then **Demo Day row**.

**Profile-completion prompt** (`MatchabilityRow`): amber-wash row, `padding 22px 24px`.
- Left: **progress ring**, 58px, 4px stroke, amber arc on `--cb-border` track, center label
  "2/4" in mono. (Fraction = profile completeness toward matchability.)
- Body: title **"See who's relevant to you"** (16.5px semibold); one line:
  "Add your **sector** and **what you're looking for** — that's how we find the right
  people for you." (bold words = `--cb-text`, rest `--cb-muted`).
- Right: filled dark button **"Complete profile →"** (the only filled button on Home;
  justified because it's self-serve activation, not an external commitment).

**Builders relevant to you** section is rendered **locked** (`LockedBuilders`): a dashed-border
card with blurred ghost rows behind a translucent white overlay containing a lock icon,
"Builders relevant to you show up here", and "Add your sector and what you're looking for,
and we'll fill this in." No fabricated people.

Then **Upcoming** events section (same as matchable).

### State 2 — Matchable
Action queue: **Demo Day row (hero, first)** then **Intro row**. No profile prompt.
**Builders relevant to you** section populates with real matches (see BuilderRow). Then
**Upcoming** events.

- **BuilderRow**: 40px avatar; name (14.5px semibold) + optional amber tag chip
  (`--cb-tag-bg` bg, `--cb-tag-fg-strong` text, radius 4); reason line with a 4px amber dot
  ("Raising pre-seed, like you" / "Shared interest · Education"); right = "View profile →".

### Upcoming (both states)
Event rows: left 96px date block (mono relative label in amber e.g. "Tomorrow", mono time
"08:00 BRT", muted duration "1h"); body = title (15px semibold) + track (13px muted); right
= "Sign up →".

## Interactions & Behavior
- **State switch** is data-driven on `user.isMatchable` (derived — see State Management).
  No animation required for MVP; a fade/collapse of the prompt on becoming matchable is a nice-to-have.
- **Demo Day countdown** is live: `daysToClose = max(0, floor((applicationsCloseAt - now)/86400000))`.
  Applications close **2026-07-17 23:59 BRT**; session date **2026-07-29**. Update at least
  once/minute while mounted. When `daysToClose === 0`, show "Closes today" (copy TBD in PRD).
- **Copy principle (important):** headers describe the member's context ("relevant to *you*"),
  they never judge people ("worth meeting") or instruct ("should meet"). The per-row **reason**
  carries the persuasion and must always be shown — it's what keeps a recommendation from
  reading as presumptuous. Keep this rule in implementation and any future copy.
- All action links navigate; none mutate on Home (evaluate-first). "Complete profile →"
  routes to the profile editor scoped to the missing matchability fields.

## State Management
- `user.isMatchable: boolean` — **derived**, not stored. True when the matchability-required
  fields are all present. Current design assumes the gating fields are **sector** and
  **what you're looking for**. ⚠️ Confirm the real rule in the PRD — the ring shows 2/4, so
  there may be 4 tracked profile fields of which 2 gate matching.
- `profileCompleteness: { done, total }` — feeds the ring (design shows 2/4).
- `demoDay: { applicationsCloseAt, sessionDate, appliedByUser }` — drives countdown; if the
  member already applied, the row copy/CTA should change (define in PRD).
- `matches: Builder[]` — only populated when matchable; empty ⇒ locked section.
- `upcomingEvents: Event[]`.

## Design Tokens
Colors:
- `--cb-bg #FAFAF8` · `--cb-surface #FFFFFF` · `--cb-surface-sunken #F4F1EA`
- `--cb-text #1A1A18` · `--cb-muted #6B6B65` · `--cb-subtle #A8A8A0`
- `--cb-border #E5E5E0` · `--cb-border-strong #D6D6CF`
- `--cb-accent #D97706` (amber) · amber wash `rgba(217,119,6,0.045)`
- `--cb-tag-bg #F1E9D8` · `--cb-tag-fg-strong #8A5A12` · `--cb-success #15803D`

Typography:
- Sans: **Inter** (weights 400/450/500/600/700). Mono: **JetBrains Mono** (400/500/600).
- H1 29px / 600 / -0.026em. Row title 15.5–16.5px / 600 / ~-0.012em. Body/reason 13px / `--cb-muted`.
- Eyebrows & labels: mono, 10.5–11.5px, uppercase, letter-spacing 0.08–0.09em.

Radius: rows/cards 12–14px; buttons 8px; tag chips 4px.
Spacing: content padding `30px 44px 44px`; queue rows `18–22px 24px`; section gap ~30px.
Sidebar width 236px; content max-width 760px.

Shadow: cards use a hairline border, not shadow (one subtle `0 1px 2px rgba(0,0,0,0.04)` on the shell only).

## Assets
- `assets/crew-logo-black.png` — sidebar logo.
- `assets/member-01.png` — signed-in user avatar (sidebar). Builder/intro avatars in the
  mock are initials-on-color placeholders; replace with real member photos.
- Icons are inline SVG (nav, chevron, lock, ring) — reuse the codebase's icon set.

## Files
- `Home - Matchable States.html` — the design reference (both states, side by side).
- Source design system reference lives in the main project: `readme.md`, `styles.css`,
  `tokens/`, `ui_kits/member/`.
