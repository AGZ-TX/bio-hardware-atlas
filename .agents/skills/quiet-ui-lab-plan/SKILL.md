---
name: quiet-ui-lab-plan
description: Required before changing or reviewing any Bio Hardware atlas page, especially Blood-Test-Lab-Plan.html. Keeps human views visual and technical evidence in Markdown.
---

# Quiet UI for Bio Hardware

1. Read Alex's installed `quiet-ui` skill first. If it is not available, apply this project version. Compare the page to the current Specimen Spectrum on desktop and phone before designing.
2. Start with what the reader needs to see or decide. Use a labeled picture, useful diagram, side-by-side comparison, or chart. Do not lead with a technical table, intro, tagline, stacked badges, helper copy, or tooltips. One term for each concept. Plain words first. Visuals must carry information, not decorate a report.
3. Show critical distinctions with layout: prepare vs measure; blood drawn vs liquid the lab receives vs amount the analyzer uses; retail vs bulk list vs quote. Keep estimate scope next to the number. Keep essential accuracy limits where they matter, not in a wall of warnings.
4. Give optional detail by a click or tap. No hover-only information. Keep exact values and sources reachable without exposing lab prose by default. Source-backed links may sit inside optional details. Put protocols, price evidence, source URLs, unknowns, and math in private `research/blood-lab-plan/*.md`, not in a public HTML table or in a hidden copy of the whole research report.
5. Before publishing, capture **before and after** at 390 px and 1200 px. Inspect the actual pages as a first-time viewer, write what each pass found, make a meaningful fix if anything is ambiguous, and inspect the rerender. Test keyboard, touch, switching states, sources and navigation from the atlas. Recheck the deployed page; log evidence and limitations in the private review Markdown. Do not count automated tests or cosmetic edits as independent assay/animation review cycles. Honor the separate five-cycle requirement where it applies.
