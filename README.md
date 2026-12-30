# Luxury property design
**03 / Art direction · editorial web prototype**

A premium real estate website concept by **Samuele Giovanni Lana**, focused on presenting properties as considered editorial experiences rather than generic catalogue entries. The six-page front-end prototype connects high-end presentation, practical property exploration and service-oriented interfaces.

> **Portfolio disclosure:** The images below are **anonymized illustrative reconstructions, not original screenshots**. Every property illustration is newly drawn, every listing and interface label is synthetic, and the placeholder brand does not identify a real business. They communicate the design principles observed in the original prototype without publishing its assets or source.

![Anonymized editorial discovery concept](assets/editorial-discovery.svg)

*Figure 1 — A reconstruction of the visual-first, image-led discovery experience. Original vector artwork and fictional listings.*

## The design problem

Real estate interfaces have two competing jobs: communicate the atmosphere of a property and help visitors quickly narrow a collection. In a premium brand context, an overly dense catalogue can flatten the sense of place; an overly editorial landing page can hide the practical routes towards details and enquiries.

This prototype explores a balance between both. Its visual language is supported by shared dark text, restrained red accents, generous light spaces, serif display typography and more utilitarian sans-serif text. Property imagery has prominent placement, while listing-specific controls sit in clearly defined areas.

## Design decisions

| Challenge | Approach observed in the prototype | Why it matters |
|---|---|---|
| Establish a premium voice | Large serif display titles, image-led sections and restrained accent colour | Keeps the property and its atmosphere at the centre of the composition |
| Preserve browsing clarity | A dedicated property index with checkbox controls, range input, select and cards | Separates editorial storytelling from the practical task of narrowing a collection |
| Make property details scannable | Gallery-led detail layout, supporting content and distinct call-to-action areas | Helps visitors move from visual interest to relevant details without overwhelming the page |
| Separate service from discovery | Dedicated valuation form and separate tracker interface with chart and summary elements | Allows functional tasks to take priority when the visitor is no longer simply browsing |
| Support different screen widths | Responsive grid and spacing utility classes across the six pages | Shows consideration of adapting layout from narrow screens to wide screens; device testing remains necessary |

![Anonymized property detail, valuation and tracking concept](assets/property-service-journey.svg)

*Figure 2 — An original reconstruction of the property-to-service journey. The form labels, artwork, chart and indicators are fictional; no real records or measurements appear.*

## Information architecture

The project contains six HTML pages. The original source includes navigation from the landing page to its primary destinations, and the listing index links to the detail page. The diagram expresses the intended experience structure, not an assertion that every possible interaction is wired or deployed.

```mermaid
flowchart LR
  A[Landing page] --> B[Property index]
  B --> C[Property detail]
  A --> D[Brand introduction]
  A --> E[Valuation request concept]
  A --> F[Tracking interface concept]
```

| Page | Purpose | Verified interface elements |
|---|---|---|
| Landing | First impression and access to key routes | Image-led content, responsive card layouts, navigation links |
| Collection | Explore a property catalogue | Listing cards, checkbox controls, range slider and select |
| Property detail | Present a selected property | Image gallery, responsive content grid, buttons |
| Brand introduction | Present the business identity | Typography, image composition and a responsive multi-column layout |
| Valuation | Explore a short service request | Dedicated form structure with four inputs and a button |
| Tracker | Explore the service dashboard concept | Separate layout, summary blocks, sidebar and a Chart.js canvas |

## Front-end implementation

- **HTML**: multipage architecture with shared visual conventions and links between the primary destinations.
- **Tailwind CSS**: utility-based layout, responsive breakpoints, typography, spacing and reusable-looking UI treatments.
- **JavaScript**: inline scripts include front-end configuration and a chart concept in the tracking view.
- **Visual system**: repeated serif/sans hierarchy, restrained accent colour, rounded controls/cards and image treatments with object-cover and overflow handling.
- **Charts**: Chart.js is included in the tracker prototype; no live data integration is claimed.

### Technical boundaries and production considerations

This is a front-end design prototype. A visual filter interface does not by itself prove a working filtering engine, and a form does not establish a working valuation service. Static source inspection did not establish a connected API, persistent state, authenticated tracking, validation coverage, accessibility conformance or live deployment. These would be necessary follow-up tasks for a production version: connect a validated property data source, implement explicit filtering state, verify responsive breakpoints and keyboard accessibility, and connect securely handled form/consent flows with a properly authenticated service.

## Privacy and usage

Only this explanatory write-up and two newly created, self-contained vector illustrations are included. No original implementation files, brand assets, listing images, personal records, confidential details, endpoints, credentials or actual project metrics are distributed. The reconstructed illustrations are not pixel-identical and are not an interactive version of the original project.

### Selected work
- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[View the complete selected-work portfolio →](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
