---
name: Canvas to Tasks
description: Your Canvas assignments, on your actual calendar.
colors:
  page: "#f7f4ef"
  surface: "#ffffff"
  field: "#fbf9f6"
  ink: "#1d1b18"
  ink-2: "#5a5249"
  ink-3: "#685f55"
  ink-4: "#746a5e"
  brand-ink: "#3a352f"
  sand-light: "#f3e6d3"
  sand-mid: "#ecd7bd"
  sand-deep: "#e6cba9"
  line: "#ece5da"
  line-strong: "#d9cfc1"
  rust: "#c2410c"
  moved-from: "#b9ab98"
  amber: "#f59e0b"
  amber-hover: "#f8ac2c"
  ok: "#2f6b37"
  ok-tint: "#e7f0e2"
  idle-tint: "#f1ebe2"
  info: "#3b4f2c"
  info-tint: "#edf1e4"
  warn: "#7a4a00"
  warn-tint: "#fbefd9"
  danger: "#a8231a"
  danger-tint: "#fbe8e5"
  selection: "#f1d3ac"
typography:
  display:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "88px"
    fontWeight: 500
    lineHeight: 0.92
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 66"
  sheet-title:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "58px"
    fontWeight: 500
    lineHeight: 0.96
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 66"
  headline:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "46px"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.035em"
  quote:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "34px"
    fontWeight: 400
    lineHeight: 1.36
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: "-0.02em"
  lede:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "13.5px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  link: "4px"
  chip: "8px"
  pill-item: "10px"
  flash: "12px"
  control: "14px"
  card: "24px"
  sheet: "28px"
  frame: "30px"
  full: "999px"
spacing:
  frame-inset: "12px"
  card-pad: "30px"
  sheet-pad: "40px"
  section-gap: "130px"
  column: "1120px"
components:
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.page}"
    rounded: "{rounded.full}"
    padding: "13px 22px"
  button-amber:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "13px 22px"
  button-amber-hover:
    backgroundColor: "{colors.amber-hover}"
  button-quiet:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "11px 18px"
  input-link:
    backgroundColor: "{colors.field}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "50px"
    padding: "0 14px"
  sheet:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.sheet}"
    padding: "40px 40px 30px"
    width: "540px"
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-pad}"
  sync-tag-on:
    backgroundColor: "{colors.ok-tint}"
    textColor: "{colors.ok}"
    rounded: "{rounded.full}"
    padding: "5px 11px"
  sync-tag-idle:
    backgroundColor: "{colors.idle-tint}"
    textColor: "{colors.ink-3}"
    rounded: "{rounded.full}"
    padding: "5px 11px"
  closer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.page}"
    rounded: "{rounded.frame}"
    padding: "70px 64px"
---

# Design System: Canvas to Tasks

## Overview

**Creative North Star: "The Sand Desk"**

Every page opens on one large, softly rounded sand-coloured frame set into a warm off-white page, like a sheet of paper on a desk in late-afternoon light. On the home page the student's own kind of week sits on that sand: a Google Calendar week, slightly tilted, with a real phone showing Google Tasks running off the frame's bottom edge. Everywhere else the sand holds a single white card with the one thing to do on that page. The product is the picture; there is no decoration besides it.

Type is one family, Archivo, used two ways: tall and narrow (width 66%) for the headlines, at its normal width and regular weight for everything else. The narrow headline is the one strong choice on each page, and the rest stays quiet. Colour is mostly sand, ink and white. Google's own blue appears only inside the recreated Google screens, burnt orange marks a date that moved, and amber is kept for the single call to action in the dark closing panel.

The site was redesigned away from a cobalt SaaS look and from themed concepts. Every page is light; there is no dark mode. It refuses centred hero headlines, icon-card grids, eyebrow labels, handwriting fonts, themed costumes, blurred or raw-dropped screenshots, and fake device bezels on mismatched grounds. Logos stay out of the way: the brand is the plain name in small type.

**Key Characteristics:**
- One sand frame per page (12px inset, 30px corners), on a warm off-white page.
- Archivo only: narrow for headlines, normal width for everything else.
- The product itself is the imagery: a recreated Google Calendar week and the owner's real, redacted Google Tasks screenshots in a slim phone frame.
- Inner pages are a single centred white card: one heading, one task, quiet text links for everything else.
- Concise pages with a real close: the home page ends on a dark ink panel with an amber button.

## Colors

Sand, ink and white, with three small accents that each have exactly one job.

### Primary
- **Ink** (#1d1b18): headlines, body emphasis, the primary pill button, and the dark closing panel.
- **Sand Light / Sand Mid / Sand Deep** (#f3e6d3 / #ecd7bd / #e6cba9): the frame's 160° gradient, light at top left to deep at bottom right. Used only for the frame.

### Secondary
- **Burnt Orange** (#c2410c): the moved due date ("Mon 21") and nothing else.
- **Amber** (#f59e0b, hover #f8ac2c): the Sign in button in the dark closing panel only.
- **Moss** (#2f6b37 on #e7f0e2): the "Syncing daily" tag and success ticks.

### Neutral
- **Page** (#f7f4ef): the warm off-white ground around the frame.
- **Surface** (#ffffff): cards and the inner-page sheet.
- **Field** (#fbf9f6): input backgrounds.
- **Ink 2** (#5a5249): ledes and the hero proof line.
- **Ink 3** (#685f55): card text, hints, secondary text links.
- **Ink 4** (#746a5e): footer, captions, placeholders.
- **Brand Ink** (#3a352f): the plain "Canvas to Tasks" name in the nav.
- **Line / Line Strong** (#ece5da / #d9cfc1): dividers, input borders, the quiet button outline.
- **Idle Tint** (#f1ebe2): the "Not syncing yet" tag.
- **Notice tints:** info #3b4f2c on #edf1e4, warning #7a4a00 on #fbefd9, error #a8231a on #fbe8e5.

### Named Rules
**The One Job Rule.** Each accent has one use: burnt orange for a moved date, amber for the closing call to action, moss for "it's working". If a new element wants an accent, it doesn't get one.

**The Google Blue Rule.** Google blue (#0b57d0) lives only inside the recreated Google Calendar and Google Tasks screens, which keep Google's real colours so they read as the real apps. It is never a site colour.

## Typography

**Display and Body Font:** Archivo (variable: width 62–125%, weight 400–600), self-hosted, with a system sans fallback. One family carries the whole site.

### Hierarchy
- **Display** (500, 88px, line-height 0.92, -0.02em, width 66%): the home headline only, "Your assignments, on your actual calendar." Steps to 80px under 1400px wide, 72px under 1200px, and clamp(48px, 13.5vw, 84px) once the hero stacks.
- **Sheet Title** (500, 58px, line-height 0.96, width 66%): the heading on inner-page cards ("You're all set."), and 64px on the legal pages. 46px on phones.
- **Headline** (400, 46px, line-height 1.08, -0.035em, normal width): home section headings and the closing panel. 34px on phones.
- **Quote** (400, 34px, line-height 1.36, -0.03em): the founder note. 24px on phones.
- **Title** (500, 19px, -0.02em): card headings.
- **Lede** (400, 19px hero / 15.5px sheet, line-height 1.5): the sentence under a heading.
- **Body** (400, 15–16px, line-height 1.5; 1.7 on legal pages): card text and documents.
- **Label** (500, 13.5px): form labels; small text (13–14px) for hints, tags and footer.

### Named Rules
**The One Loud Line Rule.** Only headings use the narrow width. Everything else is Archivo at normal width and regular weight; nothing else on the page competes with the headline.

**The Number Rule.** Counts on the sync result (new events, tasks updated) use the narrow display width at 48px with tabular figures.

## Layout

- **Frame:** 12px inset from the viewport (8px on phones) with 30px corners (24px on phones). The home frame is clamp(700px, 100svh − 40px, 860px) tall. Inner-page frames fill the viewport height and centre one card.
- **Home hero:** content sits in a centred 1416px stage. Copy is 560px wide at 64px from the left and 150px from the top; the calendar is 700px wide at 640px, rotated −2°; the phone is 300px wide, rotated 3°, overlapping the calendar's lower right. Under 1400px and 1200px the visual scales (0.86, 0.72). Under 1100px everything stacks: copy first, then the visual at reduced scale, with the frame cropping the phone.
- **Home sections:** a 1120px column (100% − 48px on small screens), 130px between sections (96px on phones), three equal cards with 16px gaps (two columns under 1100px, one under 760px).
- **Inner pages:** one sheet, 540px wide (760px for legal pages, top-aligned 56px down instead of centred).
- **Rhythm:** more space above a heading than below it; tight groups inside cards (8px heading to text, 24px to content).

## Elevation & Depth

Mostly flat and tonal: white on sand, white on off-white. Shadows exist only to lift a physical object off the sand.

**Shadow Vocabulary**
- **Sheet lift** (`0 1px 2px rgba(60,40,20,.06), 0 30px 60px -34px rgba(60,40,20,.4)`): the inner-page card floating on the sand.
- **Calendar lift** (`0 1px 2px rgba(0,0,0,.06), 0 24px 50px -26px rgba(20,20,40,.35)`): the recreated Google Calendar.
- **Phone lift** (`0 1px 2px rgba(40,25,10,.3), 0 50px 80px -30px rgba(60,35,10,.55)`): the phone.
- **List lift** (`0 1px 2px rgba(0,0,0,.05), 0 12px 30px -18px rgba(60,40,20,.3)`): the Google Tasks list inside the first home card.
- **Button hover** (`0 10px 22px -12px rgba(29,27,24,.55)` with a 1px rise): the ink pill only.

### Named Rules
**The Warm Shadow Rule.** Shadows are tinted warm brown, have a real vertical offset and a soft negative spread, and are never zero-offset glows. Home cards on the off-white page take no shadow at all.

## Shapes

One family of soft, generous corners that step down with size: frame 30px, sheet 28px, cards 24px, the Tasks list 18px, inputs 14px, notices 12px, nav items 10px, date chips 8px. Buttons, tags and the nav pill are fully rounded (999px). Dividers are 1px lines in Line (#ece5da). There are no one-sided borders or accent bars.

## Components

### Buttons
Calm, fully rounded, sentence case.
- **Ink** (primary): ink background, off-white text, 600 weight 15px, 13px × 22px padding (14px on the left when it carries the Google mark). Hover rises 1px with a warm shadow; active scales to 0.98.
- **Amber**: the closing panel's Sign in button only, ink text, hover #f8ac2c.
- **Quiet**: transparent with a 1px Line Strong inset outline, 500 weight 14px; hover tints the background.
- **Google mark**: a 24px white circle holding the four-colour G, inside the Sign in buttons.
- **Text button**: 13.5px Ink 3 text with no chrome, for secondary actions (Delete calendar link, Back to home); the destructive one is danger red.

### Navigation
The plain name "Canvas to Tasks" (15px, 500, Brand Ink) at top left, with no symbol. At top right, a pill of links on translucent white (60%), 5px padding, 14px corners; the current page gets a solid white 10px-rounded item. Signed out: Home, How it works, Privacy, GitHub. Signed in: Home, GitHub, Log out. On phones only the last link stays. The browser-tab icon is a thin grey calendar outline with a tick.

### The Sheet (inner pages)
One white card centred on the sand, with exactly one job. The same sheet carries the signed-in home, the import page, the sync result, and the 404 page ("This page isn't here." with a Back to home button). Top row: avatar (28px circle, the Google photo or an initial on #d9c3a5) with the email, and the sync tag at the right. Then the sheet title, any notices, the link field with Sync now beside it, and a divider with quiet text actions underneath. On phones the button drops under the field and fills the width.

### Sync Tag
A small pill at the sheet's top right: "✓ Syncing daily" in moss on #e7f0e2 when a link is saved, "Not syncing yet" in Ink 3 on #f1ebe2 when it isn't.

### Inputs
50px tall, 14px corners, Field background, 1px Line Strong border; hover darkens the border, focus turns it Ink with a 4px soft ink ring. Error and warning states recolour the border, with the message right under the field. The instructions line appears only when no link is saved yet. On computers it reads "In Canvas, open Calendar and choose Calendar Feed to copy your link."; on phones and touch tablets it explains that the Canvas app doesn't show the link and walks through getting it from the phone's browser in desktop-site mode.

### Notices
12px-rounded tinted blocks (info, warning, error) at 14px. Notices that repeat what the heading or tag already say are not shown.

### Home cards
White, 24px corners, 30px padding, 380px minimum height, no shadow. A title and one sentence at the top; the demonstration (the Tasks list, the moved date, the phone) sits at the bottom of the card in normal flow, so it never overlaps the text. Only the phone may run off a card's bottom edge; nothing else is cut mid-line.

### Signature: Calendar and phone
A recreated Google Calendar week (December 2026, Sunday to Saturday, with today on Tuesday 15th) with blue assignment chips above muted Lecture, Seminar, Lab and Office hours blocks, and a phone with a slim dark-titanium frame around the owner's real Google Tasks screenshot. Both keep Google's real colours and type sizes. Demonstration names are examples ("Problem Set 4 [MATH 233]").

### Closing panel
A dark ink panel (30px corners, 70px × 64px padding) with a 46px headline, "Set it up in a minute.", and the amber Sign in button. It sits at the end of the signed-out home page only.

### Motion
One moment: on the signed-out home, the hero copy rises 14px into place, the calendar settles from −3° to −2°, and the phone settles from 6° to 3°, over 0.9 to 1.2s on the ease-out curve cubic-bezier(.16,1,.3,1), staggered by 60 to 250ms. It is switched off for reduced-motion users. Everything else only fades colour on hover (0.2s).

## Do's and Don'ts

### Do:
- **Do** put every page inside the single sand frame (12px inset, 30px corners) on the #f7f4ef page.
- **Do** set headings in Archivo at 66% width and everything else in Archivo at normal width.
- **Do** show the product itself, the recreated Google Calendar week and the real Tasks screenshot, as the home imagery.
- **Do** give inner pages one white sheet with one job, and push secondary actions into quiet text buttons.
- **Do** keep status as the small sync tag beside the email, and hide notices the card already states.
- **Do** end content inside a card cleanly; only a phone may run off an edge on purpose.
- **Do** keep all styling in `static/css/styles.css` and fonts and images self-hosted.

### Don't:
- **Don't** add a dark mode, a theme toggle, or a second typeface.
- **Don't** use Google blue, or any new accent, outside the recreated Google screens.
- **Don't** draw a logo mark that pulls attention; the brand is the plain name.
- **Don't** use centred hero headlines, icon-card grids, eyebrow labels above headings, or section numbers.
- **Don't** use handwriting fonts, themed costumes, blurred screenshots, or device bezels on mismatched grounds.
- **Don't** return to an empty banner with a billboard heading above a generic form on inner pages.
- **Don't** add copy like "Dates only, no times" or setup instructions to the everyday signed-in card.
