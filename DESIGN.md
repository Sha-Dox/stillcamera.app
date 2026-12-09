---
name: Still
description: A lighting-gel swatchbook laid open on a lightbox; pick a gel and the photo re-develops.
colors:
  lit: "#fafcfc"
  paper: "#eef0ee"
  ink: "#141617"
  ink-2: "#474c50"
  rule: "#dde2e4"
  cover: "#17191a"
  cover-text: "#f4f6f6"
  cover-muted: "#ccd1d3"
  rivet: "#2a2e31"
  gel-warm: "#f2b632"
  gel-sunset: "#ef7a2c"
  gel-rose: "#e5607e"
  gel-night: "#6f4fc2"
  gel-cold: "#3d76d6"
  gel-teal: "#12968e"
  gel-green: "#55a43a"
typography:
  display:
    fontFamily: "Archivo Narrow, Arial Narrow, sans-serif"
    fontSize: "clamp(34px, 3.8vw, 50px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Archivo Narrow, Arial Narrow, sans-serif"
    fontSize: "clamp(32px, 4vw, 56px)"
    fontWeight: 700
    lineHeight: 1.02
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Archivo Narrow, Arial Narrow, sans-serif"
    fontSize: "19px"
    fontWeight: 700
    lineHeight: 1.3
  tab-number:
    fontFamily: "Archivo Narrow, Arial Narrow, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1
    fontFeature: "tnum"
  body:
    fontFamily: "Archivo, -apple-system, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  body-small:
    fontFamily: "Archivo, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "Archivo Narrow, Arial Narrow, sans-serif"
    fontSize: "13px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.04em"
  readout:
    fontFamily: "ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.05em"
    fontFeature: "tnum"
rounded:
  square: "0px"
  hairline: "1px"
  icon: "6px"
spacing:
  gutter: "clamp(16px, 4vw, 56px)"
  mat: "14px"
  mat-small: "10px"
  row: "18px"
  strip: "24px 28px 24px 56px"
  section: "clamp(72px, 12vh, 140px)"
components:
  launch-button:
    backgroundColor: "{colors.lit}"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.hairline}"
    padding: "17px 24px"
  launch-button-hover:
    backgroundColor: "{colors.gel-warm}"
    textColor: "{colors.ink}"
  cover-strip:
    backgroundColor: "{colors.cover}"
    textColor: "{colors.cover-text}"
    rounded: "{rounded.square}"
    padding: "{spacing.strip}"
  gel-strip:
    backgroundColor: "{colors.gel-warm}"
    rounded: "{rounded.square}"
    height: "44px"
  gel-tab:
    backgroundColor: "{colors.lit}"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.hairline}"
    padding: "3px 12px"
  mat:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.square}"
    padding: "{spacing.mat}"
  image-label:
    backgroundColor: "{colors.lit}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.square}"
    padding: "6px 8px"
  spec-row:
    textColor: "{colors.ink-2}"
    typography: "{typography.body}"
    padding: "{spacing.row} 0"
---

# Design System: Still

## Overview

**Creative North Star: "The Gel Swatchbook on the Lightbox"**

The page is a light table. A lit, near-white ground carries ink-black print, paper mats that hold photographs like slides, crop marks and hairline rules, and one object that brings all the colour: a lighting-gel sample book fanned open from a single rivet. Colour is never decoration. It is the product's control (the lead colour Dynamic builds a look around), so it appears only as saturated translucent gels, and the photograph beside them is what answers.

Density is calm and print-like: big narrow headlines, generous section air, data set like a spec sheet (number, name, value). Black cover strips are the book's covers and carry the most important words and the launch action. Motion is physical and sparing: the book fans open once on load, a chosen gel slides out of the fan, the photo cross-fades as it re-develops.

Confirmed rejections: grain, sprocket holes, light leaks and other film props; glow; the dark device-mockup hero with a feature-card grid. This world is light-only by design.

**Key Characteristics:**
- Lit white ground, ink print, and seven gels as the only chroma.
- Archivo Narrow Bold for everything printed on a tab, cover or label; Archivo for reading.
- Square-cut strips riveted to one pivot; translucent gels multiply where they overlap.
- Photographs sit in paper mats with hairline crop marks, lifted by one soft shadow.
- Numbers are tabular data (hue degrees, lift, live readout), never ornament.

## Colors

A neutral light-table palette with seven saturated gels; chroma is reserved for the gels and the photograph.

### Primary
- **Warm Amber Gel** (gel-warm): the default lead colour and the house accent. Also the launch button's hover fill and the text-selection colour, so interactive warmth always reads as "a gel".

### Secondary
The other six gels are peers of Warm, each the strip colour for one Dynamic lead colour, in this fixed order: **Sunset Orange** (gel-sunset), **Rose Pink** (gel-rose), **Night Violet** (gel-night), **Cold Blue** (gel-cold), **Teal** (gel-teal), **Leaf Green** (gel-green). Sunset also serves as the text caret colour.

### Neutral
- **Lit White** (lit): the page ground, the brightest surface; also the fill of tabs, image labels and the launch button on black.
- **Mat Paper** (paper): photo mats, one step darker than the light they lie on.
- **Print Ink** (ink): text, crop marks, focus outlines, the selected tab's ring.
- **Grey Ink** (ink-2): body copy beside headlines, spec-sheet definitions, notes, tab data lines.
- **Hairline Grey** (rule): section rules, spec-row rules, the header's bottom edge.
- **Cover Black** (cover): the swatchbook's cover and back-cover strips; also the binding line under the mobile gel row.
- **Cover White** (cover-text) and **Cover Grey** (cover-muted): headline and supporting text on cover strips.
- **Rivet Gunmetal** (rivet): the rivet and punch-hole hardware on strips.

### Named Rules
**The Gel-Only Colour Rule.** The seven gels are the only chroma on the page. Neutrals carry everything else; any accent state (hover, selection) borrows a gel rather than introducing a new hue.

**The Lit Ground Rule.** The page ground is the brightest surface. Mats and paper lie a step darker on it; black appears only as cover strips and print.

## Typography

**Display Font:** Archivo Narrow (with Arial Narrow, sans-serif), self-hosted
**Body Font:** Archivo (with -apple-system, sans-serif), self-hosted
**Label/Mono Font:** ui-monospace (SF Mono, Menlo), only for the live readout

**Character:** A condensed grotesque printed on tabs and covers, paired with its regular-width sibling for reading. It reads like a manufacturer's swatchbook, not an editorial magazine.

### Hierarchy
- **Display** (700, fluid to 50px, line-height 1): the cover headline, one per page, balanced.
- **Headline** (700, fluid to 56px, line-height 1.02): section heads on the light ground.
- **Title** (700, 19px, 1.3): spec-sheet terms, the launch button, gel names (16px on tabs, 15px on slide captions).
- **Tab Number** (700, 22px, tabular): the gel's hue in degrees, with a regular-weight degree sign.
- **Body** (400, 17px, 1.55): reading copy, held to about 30–36em.
- **Body Small** (400, 13px): notes under photographs; tab data lines run 11.5px.
- **Label** (700, 13px, 0.04em, uppercase): image labels on the before/after only.
- **Readout** (500, 12px, 0.05em, tabular, uppercase): the live engine readout under the photo.

### Named Rules
**The Narrow Print Rule.** Anything printed onto the book (covers, tabs, labels, buttons, spec terms) is Archivo Narrow Bold. Reading copy is Archivo Regular. Nothing else.

**The Tabular Data Rule.** Numbers are data: tabular figures, real engine values only, set as a number–name–data triple on each tab.

## Layout

A max-width 1320px table centred within a fluid gutter (16–56px). The first viewport is a two-column table (about 0.82 : 1.18): the matted photo right-aligned on the left at up to 440px wide, the swatchbook (max 640px) on the right, vertically centred in the remaining viewport height. Later sections alternate copy and object in two equal columns, separated by full-width hairline rules and fluid vertical padding (72–140px). The spec sheet is a two-column definition list of hairline-ruled rows with a 9.5em term column.

At 880px and below everything stacks to one column. The swatchbook unfolds into its parts: cover strip, then the photo (about 62% width, max 270px), then the seven gels as an upright row of tabs pinned along a black binding line, then the back-cover strip. Spec rows stack term over definition.

## Elevation & Depth

Mostly flat print on a lit surface, with one soft lift for objects that physically sit on the table (photo mats, the before/after). Depth among gels comes from translucency, not shadow: unselected gels are 74% colour with multiply blending, so overlaps darken like real film; the selected gel goes opaque and slides forward.

### Shadow Vocabulary
- **Lift** (`0 1px 0 rgba(20,30,36,.08), 0 22px 44px -26px rgba(20,30,36,.45)`): photo mats and the before/after frame only.
- **Selected Tab** (`0 0 0 2px ink, 0 10px 18px -10px rgba(10,16,20,.6)`): the chosen gel's tab, a printed ring plus a short drop.

### Named Rules
**The One Lift Rule.** Only things lying on the light table get the lift shadow. Strips, tabs and text stay flat.

**The Multiply Overlap Rule.** Gels at rest are translucent and multiply where they overlap; selection makes a gel opaque, normal-blended and forward.

## Shapes

Square-cut. Gels, cover strips, mats and image labels have no radius; tabs and the launch button have a 1px hairline corner, just enough to feel die-cut. The only rounded shape is the app icon (6px). Recurring geometry from the light table: four L-shaped crop marks (18px, 1px ink) offset 10px outside each matted photo, and a circular rivet (22px: gunmetal disc, grey ring, white centre) that pins the fan and punches the back cover.

## Components

### Buttons
- **Shape:** die-cut rectangle (1px corner).
- **Launch:** lit white on a cover-black strip, ink text in Archivo Narrow Bold 19px, 17px × 24px padding. It only appears on a black strip.
- **Hover / Active:** fills with Warm Amber Gel; presses down 1px. Focus is a 2px ink outline offset 3px.

### Gel Strip (signature)
A 44px-tall square-cut strip in its gel colour, rotated in 6° steps around a pivot 28px from its left end, with a lit-white tab at the far end. Hover slides it out 12px; selection makes it opaque and slides it out 60px with a ringed tab. The group is a radiogroup, arrows move the choice. On load the fan opens from closed in a staggered 0.8s ease-out (35ms per strip) when motion is allowed. On mobile the strips stand upright in a seven-column row, tilted 1.6° apart, and the selected one rises 14px.

### Gel Tab
Lit-white printed label inside a gel: hue number in degrees on the left spanning two lines, then the colour name and a small grey data line (hue · lift). At mobile width it collapses to number over name.

### Cover Strips
Cover-black strips with cover-white Narrow headline and cover-grey copy, left padding of 56px leaving room for the rivet. The front cover carries the display headline; the back cover carries the launch button and its one-line promise.

### Mat
A paper mat (14px, 10px for small slides, 8px on mobile) holding a photograph, with the lift shadow and crop marks. Captions sit under it: the live readout plus a note, or a Narrow Bold 15px title.

### Before / After
A mat holding two aligned images split by a 2px lit line with a round lit grip; a full-width invisible range input drives the split. Uppercase Narrow labels on lit chips name each half.

### Navigation
The top edge is a hairline-ruled strip: wordmark (icon plus Narrow Bold 20px "Still"), a grey note, and a plain underlined text link pushed right. The footer repeats the hairline and underlined links in grey ink.

## Do's and Don'ts

### Do:
- **Do** keep the ground lit white (lit) and let gels be the only colour; borrow Warm for accent states.
- **Do** set printed elements in Archivo Narrow Bold and reading copy in Archivo Regular, self-hosted.
- **Do** put every photograph in a paper mat with four hairline crop marks and the lift shadow.
- **Do** show real engine numbers in tabular figures (hue degrees, lift, live readout).
- **Do** cut strips square and pin them with the rivet; keep corners at 0 or 1px.
- **Do** honour reduced motion: the fan-open animation runs only under `prefers-reduced-motion: no-preference`.

### Don't:
- **Don't** add grain, sprocket holes, light leaks or other film props.
- **Don't** add glow effects or extra shadow styles; there is one lift and one selected-tab ring.
- **Don't** build a dark device-mockup hero or a row of feature cards.
- **Don't** introduce hues beyond the seven gels, or use gels as background washes outside the swatchbook and its accent states.
- **Don't** round strips, mats or buttons beyond the 1px hairline corner (the app icon is the one exception).
- **Don't** load fonts or scripts from other hosts.

> Boundary: privacy.html and support.html use the separate plain `style.css` (cream ground, serif headings, light/dark). They are intentionally outside this world and are not described by this file.
