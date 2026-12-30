# Luxury property design — Paradisi Immobiliare

**[Open the original frontend preview ↗](https://usersamuel123.github.io/luxury-property-design-case-study/)**
**03 / Art direction · original multipage front-end prototype**

An editorial real estate website concept by **Samuele Giovanni Lana**, focused on presenting properties as considered visual experiences rather than generic catalogue entries. This repository now hosts the original project front-end as a portfolio demonstration, with narrowly scoped privacy and safety adjustments, rather than a synthetic redesign.

> **Portfolio disclosure:** This is an independent, non-official design prototype. The original source presentation, design, typography, layout, navigation and existing public-facing image references are retained. The displayed listings, profiles, tracker values and service claims are demonstration content; the site does not provide real estate services.

## Explore the project

Run or serve the project as a static website, beginning with `index.html`. The navigation connects the original six HTML documents.

| Original page | Purpose | Interface features |
|---|---|---|
| [index.html](index.html) | Landing | Hero and editorial introduction, selected properties, tracker preview, principal navigation |
| [immobili.html](immobili.html) | Collection | Listing cards, checkbox controls, range slider and zone selector |
| [dettaglio.html](dettaglio.html) | Property detail | Image gallery, compact specifications, description, agent card and action buttons |
| [chi-siamo.html](chi-siamo.html) | Brand introduction | Editorial typography and responsive team-profile composition |
| [valutazione.html](valutazione.html) | Valuation request | Dedicated form structure; submission prevented locally |
| [tracker.html](tracker.html) | Tracking concept | Separate dashboard layout, static summary metrics and Chart.js visualisation |

## Design challenge and rationale

Premium property interfaces need to communicate the atmosphere of a space without sacrificing the basic task of finding relevant listings. This project explores that balance through large serif headings, image-led compositions, a strong but restrained red accent, generous backgrounds and utilitarian text styles.

| Challenge | Approach observed in the original implementation |
|---|---|
| Brand presentation | Hero imagery and confident display typography establish the editorial identity |
| Property discovery | Dedicated index separates catalogue browsing from the landing-page narrative |
| Detail hierarchy | Gallery, specifications and action area present property details in a scannable sequence |
| Service workflow | A dedicated valuation page groups the inputs and service explanation |
| Tracking concept | A separate dashboard presents summary indicators and a chart concept |
| Responsive layout | Utility breakpoints and grid classes explore adaptation to different screen widths |

## Information architecture

```mermaid
flowchart LR
  A[Landing page] --> B[Property collection]
  B --> C[Property detail]
  A --> D[Brand introduction]
  A --> E[Valuation]
  A --> F[Tracker concept]
```

## Technology and implementation

- **HTML**: original multipage front-end with shared visual language.
- **Tailwind CSS**: utility-based layout, responsive breakpoints, typography and visual styling.
- **Google Fonts**: original font references for Inter and Playfair Display.
- **Font Awesome**: original icon library.
- **Chart.js**: original chart implementation in the tracking view.
- **Unsplash**: original public image URL references; the photos are not downloaded or re-hosted in the repository.

This is a static front-end prototype. The original collection controls and action buttons do not by themselves establish live filtering, contact or valuation functionality. The tracker is not a real authenticated area and its contents are illustrative. No backend, account credentials, private records, API keys or production deployment are supplied.

## Privacy and safety adjustments

The publicly served six pages are derived directly from the selected local project; no visual redesign or new content architecture has been substituted.

- A small portfolio-only / non-official disclosure and non-indexing metadata were added.
- The incomplete original team sample profiles were anonymized where names could not be verified as public staff. The agency's public identity, public business address and publicly listed representative name remain, with stock profiles explicitly marked illustrative.
- A potentially identifying residential address and recipient name in the tracker preview were removed; sample feedback was anonymized. The remaining static metrics are demonstration values.
- The valuation form does not transmit or store information. Submission is intercepted locally, and users are told not to enter personal data.
- Original public-facing image and library URLs are preserved exactly. This repository does not fetch or duplicate the original remote photos.

### Selected work
- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[View the complete selected-work portfolio →](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
