---
created: 2026-08-30
updated: 2026-08-31
author: Marcus Udén (Codex)
source_tool: Codex Desktop
source: saved Repository Interview preview and user request
type: reference
status: active
review_status: pending
visibility: public-safe
tags: [design, paper-trail-evidence, recruiter, portfolio]
---

# Paper Trail Evidence

## Intent

This site uses the **Paper Trail Evidence** design system. It presents evidence of product judgment, execution, and AI-native workflow design. It must feel restrained, editorial, and credible. It must not look like a generic AI product, a developer dashboard, or a personal branding template.

The design uses warm paper, dark ink, and small gold and teal accents. Hierarchy, spacing, and evidence labels do most of the visual work.

## Principles

1. Lead with the hiring case.
2. Make claims easy to scan.
3. Place evidence close to each claim.
4. Use hierarchy before decoration.
5. Keep each page readable in print.
6. Show status and evidence boundaries clearly.

## Tokens

```css
:root {
  --paper: #f7f3eb;
  --surface: #fffdf8;
  --ink: #171815;
  --muted: #626159;
  --line: #d8d1c4;
  --gold: #9a601e;
  --gold-soft: #efe1ca;
  --teal: #2f6656;
  --teal-soft: #dce9e3;
  --dark: #11120f;
  --dark-soft: #1b1d18;
  --dark-muted: #b8b1a4;
  --dark-line: #3d4038;
  --focus: #075ea8;
}
```

Do not use gradients, neon colors, purple AI effects, decorative glow, large rounded containers, or skill bars.

## Typography

Use a system-first sans-serif stack for reading text, Georgia/Times New Roman for editorial headings, and IBM Plex Mono/Consolas for labels and metadata. Keep body text between 15 and 18 pixels with generous line height. Use compact uppercase only for short evidence labels. Keep meaningful gold/amber text at or above 0.8rem. Keep long reading lines between 55 and 72 characters. The Repository Interview is the reference treatment: its readable body copy and prompt chips use the same 1rem sans-serif text size; only the chip line height and padding are compact.

## Layout

The default reading order is:

1. Identity and value statement.
2. Two-minute hiring brief.
3. Claim-to-evidence summary.
4. Selected proof library.
5. Working method.
6. AI-assisted review prompt.
7. CV and conversation call to action.

Use a centered 1120-pixel content column. Use a 12-column grid on wide screens and one column below 760 pixels. Keep interactive targets at least 44 pixels high. Preserve visible focus and the same content order at every supported width.

## Components

- Identity block: role posture, value statement, and the three-part support line.
- Hiring brief: fit for hands-on product work before employment chronology.
- Claim-to-evidence card: one precise claim, one interpretation, and one evidence link.
- Proof card: problem, decision, evidence status, and next action. A second, subordinate proof card uses a "Supporting proof" pill instead of "Lead proof" and omits the primary pill entirely.
- Process strip: Discover → Define → Build → Improve. A second, human-gated system-loop strip can sit beneath it: Execute → Review → Detect pattern → Human gate → Promote → Next cycle.
- Repository Interview panel — canonical component: use the combined Repository Interview preview as the final dark interview-panel treatment and stable component-level decision, not as a replacement for the full site identity. Keep the surrounding page free to use the broader light Paper Trail Evidence system.
  - Use a deep olive-black surface, quiet borders, warm ivory text, and a large tightly set Georgia/Times New Roman heading.
  - Place a readable gold/amber mono kicker above the heading, with at least `0.8rem` text, `1.3` line-height, and about `1.1rem` space below it.
  - Use two columns on wide screens and collapse to one column below 760 pixels.
  - Use a near-black prompt window with IBM Plex Mono/Consolas text, visible scrolling, preserved line breaks, and safe wrapping.
  - Keep the gold primary action, dark olive secondary controls, visible borders, clear focus states, and 44-pixel minimum targets.
  - Preserve the behavior: example chips fill the input, the generator creates a recruiter interview prompt, and copy provides a visible success or fallback state.
- Do not apply the dark panel, dense prompt window, or its button treatment to every section. Reuse it where an interactive evidence interview is needed.
- Loop diagram: the light-context counterpart to the system-loop strip, used on the recursive-workflow supporting-proof page (not inside a dark section). A numbered step list plus a two-path branch card (confirmed pattern vs. one-off) showing the human-gate outcome. Uses root tokens only (`--gold`, `--teal`, `--line`, `--surface`, `--muted`) — never the process strip's dark-only hardcoded colors, since this component can appear on a light `.section`.
- Decision log: a stacked, single-column list of tagged, dated entries (date, capability-tag pills, one-line why, one-line what-it-shows), auto-published weekly directly as static HTML (never client-fetched) so the content is present in the raw page a non-JS-executing reader or agent receives. Reuses `.limitations-list--stacked`'s bordered-stack pattern rather than a card grid, to read as a scannable log, not a case study. A companion `site/evidence/decision-log.json` carries the full structured history for programmatic readers; `site/evidence/decision-log-tags.json` carries the current tag taxonomy. Renders an explicit "no entries yet" state when empty.
- The Earned Signal story: an evidence-backed product playback under the stable `proof/job-agent/` route. `Job-agent` is the historical project label; recruiter-facing current-state copy uses Earned Signal while preserved historical editions keep their original naming. Static HTML is the canonical fallback: a stable left-to-right desktop chapter strip links to complete chapter records, and each record keeps its date, public evidence edition, product change, mechanism, decision annotation, recruiter capability signals, next question, evidence links, and reviewed screenshot together. JavaScript progressively enhances the same records with Previous, Play from origin, Pause, Current state, and slider controls. Play always starts at the public origin; reduced-motion mode requires manual advance. At a historical chapter, later chapter markers are unavailable. On mobile, retain the vertical chronological trail. Do not present public proof-capture dates as private build dates. Do not use force-directed layouts, decorative graph effects, or colour-only meaning.
- AI review prompt: public evidence only, evidence separated from inference. The hero can offer a secondary "Review fit with AI" action beside the primary CV action, linking to this section rather than duplicating its copy control.
- AI review prompt: public evidence only, evidence separated from inference. The hero can offer a secondary "Review fit with AI" action beside the primary CV action, linking to the Repository Interview section rather than duplicating its copy control.
- Contact panel: CV download, interview request, email, and copy-email fallback.
- Header repository link: a quiet, muted-color link in the masthead pointing to the public GitHub repository. It never competes visually with the primary conversion actions and is hidden below 760 pixels.
- Status labels: compact pills for evidence and product maturity. Known values include "Released — closed beta", "Invite-only", "Lead proof", and "Supporting proof". Historical pages may retain "Work in progress" or "Working title" when they describe an earlier evidence edition.

## Earned Signal — lead proof card identity

Only the Earned Signal project heading in Selected proof uses the approved product lockup (four gold bars, wordmark, descriptor centered under the wordmark alone). Use `site/assets/images/job-agent/earned-signal-logo.svg`, a tightly cropped transparent outlined vector derived from the approved product header. Dark ink and muted descriptor adapt the mark to the existing Paper Trail Evidence surface; the product's dark identity and portfolio palette remain unchanged. No tagline or extra backdrop. Keep a semantic h3 and accessible text heading. Left-align the logo with the description, cap its width at 18.75rem, scale down responsively, and leave 1.5rem below it before the description. Preserve evidence chips, claims, links, other project titles, masthead and portfolio favicon.

## Print

Use the same semantic document for screen and print. Remove navigation and copy controls in print. Keep evidence, status, source labels, links, and contact details visible. Avoid page breaks inside evidence cards.

## Favicon — compact browser identity

The browser/tab identity uses the original **M monogram** without replacing the homepage masthead. It is a small-format extension of Paper Trail Evidence, not a new site logo or a competing visual system.

- **Shape:** dark square (#171815), editorial serif M in paper white (#F7F3EB), and a vertical gold rule (#C59752). No glow, gradients, decorative badges, or initials duplicated beside the masthead.
- **Editable master:** `site/assets/favicon.svg` (64 × 64 vector, self-contained paths, no external fonts).
- **Browser fallback:** `site/assets/favicon-32.png` (32 × 32).
- **Home-screen icon:** `site/assets/apple-touch-icon.png` (180 × 180).
- **Usage:** reference assets with relative paths from each public HTML page so both GitHub Pages project subpaths and the custom domain work. Keep the site wordmark and navigation unchanged.
- **Accessibility:** SVG includes a title; icon files are decorative browser metadata and are not evidence of product maturity.

Regenerate the PNGs from the same SVG master when changing the mark; update binary privacy-review hashes before release.
