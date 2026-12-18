# drawing-diff: Spotting What Really Changed Between Two Drawing Revisions

<!-- add image: ![drawing-diff hero infographic](images/hero-infographic.png) -->
<!-- Hero poster: CHALLENGE / SOLUTION / IMPACT layout. Left: engineer comparing two printed drawing sheets side by side. Centre: the tool reading two PDF revisions and producing a severity-ranked findings list. Right: a short, ordered review list with Critical/Major/Minor chips. -->

Every engineer who has reviewed a drawing revision knows the ritual: two PDFs open side by side, eyes jumping back and forth, hoping to catch the one tolerance that moved from ±0.1 to ±0.05. The revision cloud is supposed to help, but clouds get forgotten, and the change that matters is rarely the one that was clouded.

**drawing-diff** is a small, offline tool that takes two revisions of an engineering drawing PDF and returns a reviewer-ready list of *what actually changed*: dimension values, tolerances, notes and geometry, sorted from most to least serious.

---

## The problem

Drawing review is a high-stakes visual search task done by tired humans. The failure modes are familiar:

- **Small edits hide in plain sight.** A single digit in a dimension or a tightened tolerance looks almost identical at a glance, yet it can change how a part is made and inspected.
- **Generic PDF diff tools are noisy.** Pixel-comparison tools flag every anti-aliasing artefact, and text-diff tools do not know that `Ø90 ±0.1` is a dimension with a tolerance, not just a string.
- **Title blocks change every time.** Revision letters, dates and approval fields always differ, drowning the real changes.
- **No audit trail.** A manual review leaves no structured record of what was checked.

What a reviewer actually wants is short: *"Here are the places to look, worst first."*

## What the tool does

drawing-diff compares an old and a new revision of a vector PDF drawing and produces:

- A **console summary** with counts per severity and one line per finding, including the page and the region on the sheet.
- An optional **structured JSON result** for downstream tooling or record-keeping.
- An optional **annotated copy of the new drawing** with every finding boxed, so the reviewer can go straight to each spot.

It runs fully offline and is deterministic: the same two files always produce the same findings in the same order. That makes its output diffable and lets it act as a gate in a CI pipeline, failing a build when a change at or above a chosen severity appears.

<!-- add image: ![Annotated review PDF](images/annotated-review.png) -->
<!-- Screenshot: the annotated output PDF of a sample mounting plate drawing, with coloured boxes around the changed dimension, the tightened tolerance, the swapped note and the added hole. -->

## Key features

- **Three-pass comparison** combining the text layer, dimension parsing and a raster comparison, each catching what the others miss.
- **Dimension-aware parsing.** Changes are recognised as *dimension* or *tolerance* changes, not just "text changed". The parser understands diameter, radius, angle and thread callouts, comma or dot decimals, symmetric and asymmetric tolerances, ISO fits such as H7, and the plain-ASCII fallbacks that CAD exporters emit in place of real symbols.
- **Severity ranking** into four levels:
  - **Critical**: a dimension value or tolerance changed
  - **Major**: text was added, removed or rewritten
  - **Minor**: geometry changed in a localised region
  - **Cosmetic**: tiny pixel differences, most likely rendering noise (hidden unless asked for)
- **Region masking** to ignore areas such as the title block.
- **Text-only fast mode** when geometry changes are not of interest.
- **Configurable render resolution** for the raster pass.
- **CI-friendly exit codes** based on a severity threshold.
- **Usable as a library** as well as a command-line tool.

## How it works

The design rests on one idea: no single comparison technique is enough for an engineering drawing, so three complementary passes run and their findings are merged.

1. **Text layer.** Text spans are extracted from both PDFs together with their positions. They are matched first by position, since a revised callout usually stays within a few points of where it was, and then by content for anything left over. Unmatched spans become *added* or *removed* findings.
2. **Dimension parsing.** Any changed span is run through a dimension-notation parser. If both the old and new text parse as dimensions, the change is classified precisely: a different nominal value is a *dimension change*, a different tolerance is a *tolerance change*, and both are rated Critical.
3. **Raster comparison.** Both pages are rendered to greyscale and compared pixel by pixel. Rather than handing the reviewer a noise image, differing pixels are clustered into a handful of review regions using a coarse grid and a union-find grouping. This is the pass that catches added holes, moved views and changed hatching, none of which touch the text layer.

Finally, findings are sorted worst-first in a stable order and written to the requested outputs.

```mermaid
flowchart LR
    A[Old revision PDF] --> T
    B[New revision PDF] --> T
    A --> R
    B --> R
    T[Text layer extraction<br/>position + content matching] --> D[Dimension and tolerance parser]
    D --> M[Merge and rank findings<br/>Critical / Major / Minor / Cosmetic]
    R[Raster render and pixel diff<br/>grid + union-find clustering] --> M
    X[Ignore regions<br/>e.g. title block] -.-> T
    X -.-> R
    M --> O1[Console summary]
    M --> O2[Structured JSON]
    M --> O3[Annotated PDF]
    M --> O4[CI exit code]
```

<!-- add image: ![Architecture infographic](images/architecture-infographic.png) -->
<!-- Infographic: two PDF sheets feeding three parallel lanes (Text, Dimensions, Raster) that merge into a ranked findings list with outputs: console, JSON, annotated PDF, CI gate. -->

### Built to avoid false alarms

A comparison tool that cries wolf on an unchanged sheet is worse than no tool. The test suite treats false positives as failures: comparing a drawing against itself must produce zero findings. The repository also ships no real drawings. Its sample revisions are generated from scratch, a mounting plate with a deliberate set of differences (a dimension change, a tightened tolerance, one note swapped for another and an added hole), and the end-to-end tests assert against exactly those.

## Tech stack

- **Python 3.10+**
- **PyMuPDF** for PDF text extraction, page rendering and annotation
- **NumPy** for the pixel-level comparison and clustering
- **pytest** and **GitHub Actions** for continuous testing

## Workflow walkthrough

1. **Export both revisions** of the drawing as vector PDFs from your CAD system.
2. **Run the comparison** on the old and new files. Optionally mask the title block and choose the render resolution.
3. **Read the summary.** The console shows how many findings exist at each severity, followed by one line per finding with its page, location and a plain-language message such as "Tolerance changed: Ø90 ±0.1 to Ø90 ±0.05".
4. **Open the annotated PDF** and visit each boxed region in order.
5. **Archive the JSON** alongside the release, or let the CI job fail automatically if anything Critical slipped in.

<!-- add image: ![Console summary](images/console-summary.png) -->
<!-- Screenshot: terminal output of a comparison between the generated sample revisions, showing severity counts and the sorted findings list. Use only generated sample files, no real drawings or machine paths. -->

## Results and impact

In the documented example run on two revisions of the sample drawing, the tool reports seven findings: two Critical (a dimension change and a tightened tolerance), three Major (a removed note, an added note and the revision label) and two Minor geometry regions, including the added hole. The self-comparison test confirms zero findings when nothing changed.

Qualitatively, the value is a shift in how review time is spent. Instead of scanning a whole sheet, the reviewer starts with a short, ranked list of places to look, with dimension and tolerance changes called out explicitly and an annotated PDF that doubles as a review record. No formal time-savings figures have been measured.

## Limitations and roadmap

Current limitations:

- **Scanned drawings are out of scope.** Without a text layer only the raster pass contributes, giving regions rather than parsed dimension changes.
- **Large reflows** such as a view moved across the sheet appear as one big geometry region rather than "this view moved".
- **Clustering is approximate by design**, favouring a short review list over exact pixel membership.
- **GD&T feature control frames** are compared as text, not parsed structurally.

On the roadmap:

- OCR fallback for scanned sheets
- Structural parsing of GD&T frames
- Automatic title-block detection, so masking is no longer manual
- A side-by-side HTML report

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
