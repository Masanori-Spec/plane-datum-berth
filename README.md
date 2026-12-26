# PlaneDatumBerth v1.0.1

[配布ZIPをダウンロード](./PlaneDatumBerth-v1.0.1.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Exact, bounded planar DXF handoff with an explicit datum.**

Transfer a coplanar set of panel outlines, ornamental curves or drafting marks
from a selected axial or tilted plane into a separate 2D DXF. It does not
project away depth, guess a plane or perform general 3D unrolling. It preserves
intrinsic shape and reports where DXF ARC orientation must change. An optional
exact major-bulge split helps the tested OGR/QGIS renderer handle long arcs.

## Run
Python 3.12 and ezdxf 1.4.5 tested; offline, no service, keys or fees.
Inspect the documented profile, select your datum explicitly. From this directory:

    python3 -B plane_datum_berth.py examples/09-datum.dxf my-flat --normal 0.36 0.48 0.8 --elevation 36 --allow-arc-reversal
    python3 -B plane_datum_berth.py examples/09-datum.dxf my-compat --normal 0.36 0.48 0.8 --elevation 36 --allow-arc-reversal --split-major

The reference normal is an exact decimal unit vector, not an arbitrary
floating approximate normal. Elevation is signed distance from world origin.
Output must be a new directory. Each contains flat.dxf and trace.json,
including source SHA-256, datum basis, unit code, entity handles, orientation
sign, original/inserted-vertex evidence and ARC reversal count. Source remains
unchanged. Exit 2 = HOLD, no published output. Output is staged, re-read and
then placed as a new directory. Existing target is not overwritten.

## Supported profile
- ASCII DXF R2000 through R2018, ≤5 MB, direct modelspace geometry only,
  1..5000 entities, ≤20000 total vertices. Any audit repair/error,
  paper-space geometry or block geometry holds. The output is a new
  **geometry packet**, not full-document copy: no source headers, unused
  styles, layout definitions, metadata, handles, geolocation or ancillary
  object preservation is promised.
- LINE in WCS; CIRCLE, ARC, LWPOLYLINE in OCS with exact +datum or -datum
  extrusion; zero thickness; coordinates within ±10,000,000 drawing units.
  LINE endpoints must lie exactly on the selected plane in the decimal
  interpretation. Circle/arc center z and polyline elevation times normal sign
  must equal the declared elevation. No tolerance-based or lossy straightening.
- CIRCLE/ARC positive radius; ARC start/end distinct in [0,360), including
  wraparound. A reflected arc needs --allow-arc-reversal; the geometric
  locus is preserved but start/end traversal is reversed. Circle orientation
  is not a path contract. Direction-sensitive cutting workflows must review.
- LWPOLYLINE zero widths/const_width, open/closed only, no repeated adjacent
  vertices or orphan final bulge. 2..1000 vertices; |bulge|≤4. Normal output
  retains original vertex count/order, sign-corrected bulges and closure.
  Standard ACI 1–7 or BYLAYER color, simple enabled standard continuous
  layer names, default linetype/lineweight, no extra entity XDATA, reactors,
  extension dictionary or custom graphics metadata. Units codes 0,1,2,4,5,6
  copied. No text, splines, ellipses, 3D faces, images, hatches, inserts,
  blocks, widths, thickness, nonparallel geometry or arbitrary full CAD
  documents. Unsupported dimensional metadata or header behavior not guaranteed;
  keep the original DXF. Not a manufacturing or toolpath validator.

## Exact geometry
The source numbers from ezdxf's numeric parser are interpreted as their
shortest decimal string (Fraction), not the exact binary floating-point
bit pattern. The reference basis uses the documented arbitrary-axis
construction, requiring exactly rational normalization. WCS point maps to
(x·Ax, x·Ay), with normal dot product equal to the declared level.
If OCS normal equals -N, Ax flips, Ay stays, center/vertices map (-x,y),
and bulges flip. An ARC maps (180-end,180-start) modulo 360. No curve
tessellation in output; actual ARC and LWPOLYLINE are retained.
Every written number must be a finite decimal that survives the DXF writer
float-to-shortest-decimal round trip. Exact geometry refers to this input
profile; native floating readers have finite precision.

Optional --split-major inserts one vertex per |bulge|>1 segment when a
supported exact one-step decomposition exists. Select a same-sign first
bulge p from the fixed list ±1/2, ±3/4, ±1, ±3/5, ±1/4, ±4/5; let
q=(b-p)/(1+b*p). Both must satisfy 0<|p|,|q|≤1. Compute the insertion point
by rational rotation about the unchanged exact circle center. Original
vertices remain and the output is still an LWPOLYLINE. Exact decimal
round-trip is required for inserted coordinates and both sub-bulges.
Failure to find a representable split is a HOLD, not an approximation
or a claim that no mathematical decomposition exists. User authorization
for this explicit option is required because vertex count changes.

## Verified findings
31 synthetic fixtures, 28 generated (each normal and compatible), three
profile holds, 14 extra malformed cases, existing-output guard, and a
specific exact-split HOLD at bulge 1.234567 (normal candidate succeeds).
Ten explicit basis frames (signed cardinal axes and tilted rational frames).
Independent exact readback for all 28 and 671 seeded extra projects:
WCS lines, radius/arc parameters, all vertices, orientation and style;
native ezdxf OCS point error ≤2.85e-14. Exact circle-center/radius-squared
and bulge angle-sum equality checked for the optional splits.
GDAL 3.10.3 / QGIS 3.40.6 shared-driver direct DXF import at 2 degree
arc step: 196 features in each source/default/split group; 24,473 /
24,414 / 25,060 points. Against independently sampled analytic loci:
| Group | features above 0.03 units | maximum sampled polyline distance |
|---|---:|---:|
| Source in datum coordinates | 14 | 3.674516 |
| Normal flat DXF | 13 | 3.674516 |
| Exact split flat DXF | 0 | 0.003047 |
QGIS/OGR coordinates equal in this test; same driver, not independent CAD
importers. Native plane residual ≤2.85e-14. Naive WCS XY projection differed
on 175/196 features by >0.05 units, maximum sampled distance 305.691.
Wrong complementary ARC and bulge sign negative controls were detected.
The differences were observed for the tested long bulge examples only;
they do not imply all positive major bulges or all consumers behave this way.

Actual FreeCAD Part 1.0.0 adapter re-read both output variants: 392 entities,
696 native edges, 2,144 sampled points, native length error ≤4.27e-14;
normal/split per-entity total length difference ≤2.85e-14. Endpoints checked
as unordered pairs at native edge level; directed geometry remains a DXF
trace contract. Direct FreeCAD DXF import, AutoCAD, machining, printer output,
other versions, production files, and arbitrary normal/elevation not verified.
Native preview SVG is constructed from GDAL-imported sampled vertices in
datum coordinates, rendered by Inkscape; not direct Inkscape DXF import.

## Package
All original examples, per-case outputs and trace, native reports, negative
control, tests, bilingual guides, overview.pdf, MIT. For a full replay run
`bash tests/verify_release.sh /path/to/new/proof` using same installed tools
(Python ezdxf/NumPy/Pillow/ReportLab, system Python GDAL/QGIS, FreeCAD Part
module and Inkscape). The script compares every regenerated file.
No external font/code/assets bundled. MIT applies to this work and examples.
See SOURCES.md and verification/ for detailed evidence and version bounds.

Exact counts: delivered 56 line endpoints, 84 circles/arcs, 252 polyline
vertices, 28 explicitly authorized ARC reversals, 24 exact major-bulge splits.
Additional 671 projects: 1,342 line endpoints, 2,013 circles/arcs, 6,039
polyline vertices, 671 ARC reversals and 574 exact splits. Independent tests
use a hard-coded basis table rather than the production axis-selection rule,
and execute the same CLI entry in-process for speed.
