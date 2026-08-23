# Structure Shapes Coordination — project page

Project page for *Structure Shapes Coordination: An Empirical Evaluation of
Organizational Design Principles in Multi-Agent Engineering Design*
(Ezemba, McComb, Tucker — ASME IDETC/CIE 2026, Paper DETC2026-194645).

Deployed via GitHub Pages at <https://www.jessicaezemba.com/structure-shapes-coordination/>.

## Layout

```
index.html                     the page (static HTML + Bulma, no build step)
.nojekyll                      tells GitHub Pages to serve files as-is
static/css/index.css           styles, extended from the /oia/ project page
static/images/                 figures exported from AI/IDETC2026/PresentationArtifacts
static/ssc_paper.pdf           watermarked accepted manuscript
static/ssc_video.mp4           optional; the Video section hides itself when absent
```

## Regenerating the watermarked PDF

The PDF carries the same accepted-manuscript watermark as the `/oia/` page —
tiled "ACCEPTED MANUSCRIPT" in Helvetica-Bold 18pt at 10% opacity, rotated 45°
on a 250 × 88 lattice, plus a 7pt footer line.

```
python ../AI/IDETC2026/watermark_pdf.py ../AI/IDETC2026/IDETC_2026.pdf static/ssc_paper.pdf
```

Requires `pymupdf`.

## Deploying

This is a GitHub *project* repo, not the user site. Because
`Jezemba.github.io` carries the `jessicaezemba.com` CNAME, a project repo with
Pages enabled and **no CNAME of its own** is served at
`jessicaezemba.com/<repo-name>/`. Do not add a CNAME file here.
