# PANTARA WRATI — UI/UX Design Specification v1.1.0

## Product definition
PANTARA WRATI (Pemetaan dan Pemantauan Kualitas Air Wrati) is a public, read-only geospatial research explorer accompanying the PIXEL infographic. It presents published Sungai Wrati sampling data and separate Kabupaten Pasuruan air-monitoring metadata. It is not real-time monitoring, a regulatory dashboard, or a causal air–water attribution model.

## Information architecture
1. Overview: brand, compact cinematic hero, data counters, evidence boundary, watershed-context photo.
2. Water Explorer: interactive map, 10 markers, layer switcher, accessible site list, selected-site detail, parameter and provenance filters, chart and table.
3. Compare: selected parameter comparison between source-explicit endpoints TS1 (hulu) and TS10 (hilir). TS2–TS9 are not source-defined as a middle segment.
4. Air Monitoring: four passive-sampler campaign records and separate AQMS/SPKUA asset; no concentration chart or inferred map markers.
5. Methods & Sources: evidence classes, digitization caveats, audit issue, source register, workbook and lineage.

## User journeys
- First visit: Overview → read evidence boundary → Water Explorer → select marker/list item → inspect record/source.
- Parameter comparison: select parameter → review chart and table → compare TS1/TS10 → note endpoint-only source labels.
- Air metadata: Air Monitoring → inspect campaign/location/method → see no-concentration state → open source.
- Record audit: site detail → inspect record ID, evidence class, uncertainty, source location → open source.

## Layout and navigation
- Desktop ≥1024px: top floating pill nav; compact cinematic hero (~440px min-height, not viewport height); 2-column map/detail; full-width chart.
- Tablet 721–1023px: compact header navigation; map above details; site buttons remain accessible; charts full width.
- Mobile ≤720px: compact header with menu; persistent bottom pill navigation; hero ~390px; single-column sections; map ≥340px; data detail and charts flow vertically.
- CTA is one simple “Jelajahi Peta” button integrated into hero; no airplane icon or detached map CTA under tagline.
- Smooth scroll and active-section state; respect reduced-motion.

## Visual design system
- Brand: PANTARA WRATI; descriptor: Pemetaan dan Pemantauan Kualitas Air Wrati.
- Palette (official): navy #133478, royal #1853B1, forest #587037; river #4A7CB8, sky #82A4C6, teal #36736D, leaf #769639, moss #ABB856, earth taupe #94826F; accents #C27D3D, #CF946F, #BA9F6B, #CFA771, #F8D891, #F6EABA; neutrals #F1F3F2, #DBBDA2, #F6D393.
- Blue–green gradient anchors navigation and primary CTA; cream is a small active-state accent, not a dominant gradient stop.
- Initial overall composition guide: blue 40%, green 20%, earth 15%, gold/orange 15%, neutral 10%; not a per-component quota.
- Typography: Montserrat 600–800 headings; Source Sans 3 400–600 body; IBM Plex Mono for IDs, coordinates and metadata.
- Hero uses supplied first photo with navy/teal scrim. Supplied second photo is a watershed-context visual. Both are explicitly labeled illustrative until site identity is verified.
- Cards 14–20px radius; 8px spacing scale; strong text contrast; no text over busy imagery without overlay.

## Interaction and data encoding
- Marker and site-list activation synchronize selected site and details.
- Parameter selector updates chart and endpoint comparison. Provenance selector filters chart records only; site detail continues to show all eight values with their own status.
- Exact transcription uses solid teal square markers; digitized estimate uses orange triangle/dashed series and displays practical ± tolerance.
- Missing/unpublished values remain null and are never represented as zero.
- Chart tooltip/table include value, unit, evidence class, record ID and source location.
- Street, Satellite and Terrain base layers are selectable; provider attribution remains visible.
- Air monitoring data remains textual because source coordinates/results are not published in the cited material.
- Source URLs are restricted to HTTPS links from the controlled workbook source register.

## Accessibility and acceptance
- Visible keyboard focus; semantic nav/labels; touch targets around 44px; map has synchronized site list; chart has table equivalent; reduced motion respected.
- Test at 360px, 390px, tablet and desktop.
- Check keyboard navigation, marker popups, filters, chart/table consistency, no console errors, and all external tile attributions.

## Evidence boundaries
- 10 explicit transcriptions + 70 chart estimates. Estimate tolerance is a practical visual-reading tolerance, not a statistical confidence interval.
- TS1 upstream and TS10 downstream are source-explicit; no source-defined middle group.
- Air announcement gives campaign metadata, not concentrations; no inferred markers.
- Table 3 pollution-index conflicts are disclosed. The v1.0.0 baseline release manifest and QA-01 explicitly preserve the 70 estimates as a separate provenance class.
