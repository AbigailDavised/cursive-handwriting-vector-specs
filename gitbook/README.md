# Cursive Handwriting Vector Geometry & Classroom PDF Specification

This reference manual documents the mathematical ruling geometry, ligature bridge mechanics, and client-side vector PDF pagination rules implemented by the [PrintCursive vector worksheet engine](https://printcursive.com/).

## 1. Why Vector Geometry Matters in Elementary Penmanship

Standard HTML-to-canvas screenshot converters rasterize dotted tracing lines at 96–150 DPI, producing jagged diagonal edges on classroom laser printers and introducing 3–6% scaling drift between US Letter (`215.9 × 279.4 mm`) and ISO 216 A4 (`210 × 297 mm`). Pure vector SVG-to-PDF rendering preserves exact millimeter proportions (`1 mm = 2.83465 pt`) across every printer driver and operating system.

### Supported Ruling Standards

| Standard | Slant Angle (from vertical) | Baseline Angle | Track Structure | Target Grades |
|---|---|---|---|---|
| **Zaner-Bloser Traditional** | `14°` | `76°` | 4-line stave | G2 – G5 |
| **D'Nealian Continuous** | `29°` | `61°` | 4-line + slant rails | K – G3 |
| **Handwriting Without Tears** | `0°` | `90°` | 2-line upright track | Pre-K – G3 |
| **French NF Q 03-008 Seyès** | `0°` grid | `90°` grid | `8mm × 8mm` + `2mm` interlignes | CP – CM2 |

## 2. Five-Tier Pedagogical Scaffolding

Effective cursive acquisition transitions students from guided motor memory to independent recall within a single sheet:

1. **Tier 1 — Full Exemplar**: Solid dark model with directional entry arrows and starting dots.
2. **Tier 2 — Dotted Ligatures**: High-contrast vector dots preserving continuous-stroke bridges.
3. **Tier 3 — Faded Ghosting**: Low-opacity (`20–25%`) outline guiding rhythm and slant consistency.
4. **Tier 4 — Starting Cue**: Initial capital or entry dot only, prompting self-paced letter formation.
5. **Tier 5 — Independent Stave**: Blank calibrated four-line or Seyès ruling for unassisted writing.

## 3. Classroom Roster Privacy & Batch Pagination

Elementary teachers routinely prepare personalized tracing packets for 20 to 30 students at once. Running the entire layout and PDF export locally in browser memory guarantees zero server upload of children's names while maintaining consistent grade-level ruling across every page. Educators can test this single-PDF batch workflow in the [classroom roster PDF batch generator](https://printcursive.com/names).

For multilingual classrooms, Romance-language names combine standard Latin loops with regional frequency patterns and long multi-syllable widths. For instance, the [Santiago Spanish cursive practice sheet](https://printcursive.com/es/names/santiago) demonstrates how a seven-letter name balances opening capital stroke spacing with baseline undercurves (`a → n → t → i → a → g → o`) and a midline tow-rope exit on `o`.

## 4. Upper-Elementary Passage & Workbook Progression

Once students master isolated letters and personal names in grades 2–3, fluency develops through sustained multi-line copywork and structured weekly packets:

- **Historical Civics Copywork**: Practicing connected cursive paragraphs with capitalization, punctuation, and clause cadence—exemplified by the [U.S. Constitution Preamble cursive handwriting sheet](https://printcursive.com/worksheets/preamble-constitution-cursive).
- **Multi-Week Skill Progression**: Combining letter families (undercurve, overcurve, counterclockwise wave, and high-bridge connectors) into a cohesive sequence, as organized in the [structured K–5 cursive handwriting workbook](https://printcursive.com/workbooks/k5-handwriting).

## 5. Related Open-Source Artifacts

- **GitHub Pages HTML Specification**: https://abigaildavised.github.io/cursive-handwriting-vector-specs/
- **Read-Only MCP Geometry Server**: https://github.com/AbigailDavised/printcursive-mcp
