---
name: build-cut-and-print
description: Turn a product photo, sketch, or approved mockup and fabrication notes into registered laser-cut SVGs, editable print artwork, and full-size print images. Use for flat or layered signs, MDF and acrylic standees, matched curved trims, QR displays, and corrections when printed or cut parts fail to align.
---

# Build cut and print files

Deliver actual files. Use any vector editor or geometry library capable of writing dimensioned SVGs, plus an SVG renderer for the print image. Keep the construction independent of the editor. This document contains the full workflow.

## Read the object before drawing it

1. Inspect the reference at full resolution. Interpret the user's explanation as the assembly specification. Use the approved visual for appearance and the latest measurements for scale. On disagreement, identify the particular edge or layer involved.
2. List each physical piece in back-to-front order. Record its material, visible silhouette, through-holes, printed face, and how it locates against its neighbor. Distinguish a through-opening from a printed shadow by following the background and asking how the object is made. A printer illustration may need two triangular through-cuts beside its paper. A brass clip may be printed across an integral tab. A barely visible clear panel may carry an entire gold rim.
3. Resolve only ambiguities that change fabrication. For example, ask whether the inside or outside edge of a trim meets the MDF. If a nominal size is acceptable, choose it and state it. If fitting existing hardware requires a missing measurement, finish independent geometry and flag the affected dimension. Include a base, slot, mounting tab, or hidden extension only when requested or supported by the construction brief.
4. Put all dimensions in millimetres. Convert inches using 25.4 mm per inch. Identify whether a dimension applies to a single card, visible face, full upright, or complete assembly. Preserve measured dimensions. Record any proportions inferred from a photograph, especially behind a base. A perspective image alone cannot establish submillimetre physical dimensions.

## Construct one full-size master

Use front-view assembly coordinates with a known origin, centreline, and baseline. Rectify the photographed face from known coplanar landmarks when available. Exclude cast shadows, thickness seen from the side, and lens or perspective distortion. Use intended symmetry where the reference supports it. Mark the crown, shoulders, tangencies, scallop junctions and starts of straight runs. Fit clean arcs or Béziers through these landmarks. Retain intentional corners.

Define every coincident boundary **once**. Assign it by its physical role before constructing either part.

| Fabrication relationship | How to construct it |
|---|---|
| Gold surround sits alongside MDF | Use the MDF's outer crown as the trim's **inner** boundary. Reverse the shared contour when closing the surround. Keep the lower MDF extension continuous. |
| Gold rim glues to clear acrylic | Reuse the clear panel's **outer** crown as the rim's outer edge. Derive the separate inner contour from the desired rim width. Position the smaller printed MDF behind the clear panel. |
| Two layers share a raised tab or loop | Reuse just the exposed tab curve and hole centre and diameter. Independently construct the bodies below the junction. |
| A narrow cap glues over a back panel | Join the connecting strip and projecting tabs into one closed profile. Specify which edge or shoulder registers it against the back. |
| One printed panel suggests several components | Cut the exterior and genuine openings. Draw seams, gradients, shadows, hardware and simulated depth in the print artwork. |

Construct a constant-width rim with a geometric offset normal to the curve, with explicit joins at corners. Scaling an ellipse or shrinking a Bézier's bounding box can align the tips while leaving a variable gap through the shoulders. Check the inner offset for cusps, collapsed features and self-intersections. Treat variable width as a deliberate design choice. Never repair a shared seam by resizing the two finished pieces separately.

For example, suppose a 102 mm-wide MDF crown meets the inner edge of a 114 mm-wide acrylic surround. Place the MDF 6 mm in from each side. Set vertical placement from the specified crown or baseline. Copy the placed MDF seam into the acrylic path. The 6 mm arithmetic aligns the sides; copying the seam aligns every shoulder. Keep the translation when exporting either part in local coordinates.

## Export production files

- **Cut SVG.** Export one dimensioned file per distinct physical profile. Reuse one file with a quantity for identical blanks. Use one closed path per external boundary and per genuine internal cut. Remove duplicate edges, text, artwork, alignment guides, and hidden toolpaths. Use unfilled paths with a thin visible stroke. Keep the laser centreline at the nominal boundary. Apply kerf or joint clearance only from supplied process measurements and state where compensation was applied.
- **Editable print SVG.** Build it from the exact cut geometry. Clip the art to the same outside contour and holes for a finished-edge print. Match the cut page's physical width, height, origin and viewBox. For instance, a 3 × 4.5 inch card uses width="76.2mm", height="114.3mm", viewBox="0 0 76.2 114.3". Give replaceable text, icons and QR blocks meaningful names. Keep text editable, embed dependent images, and use available fonts. Print only the intended faces.
- **Print image.** Render the full SVG page as a transparent PNG at the requested resolution, or use 600 DPI for small detailed signage. Compute each pixel dimension as round(mm × DPI / 25.4) and write the resolution metadata. A 3 × 4.5 inch page at 600 DPI is 1800 × 2700 px. Preserve square QR modules and their quiet zones. Encode provided destinations and decode the rendered codes to check payloads. For missing destinations, use clearly disclosed replaceable samples. Keep NFC icons at the intended tag location.
- **Bleed and orientation.** Default to nominal finished dimensions when exact edge registration is requested. If bleed is requested, expand the print canvas and artwork by the agreed margin, retain the nominal trim reference, and specify the resulting origin shift. Keep the cut geometry unchanged. Supply a readable front-view master. Mirror a transfer export only when requested or confirmed for the user's workflow.
- **Assembly preview.** For layered work, render the exported parts in their documented assembly positions. Show transparent material against a contrasting background. Keep proof outlines and registration marks out of the production paths.

## Verify the files that will actually be delivered

1. Reopen the serialized SVGs. Resolve units, viewBox origins and transforms to millimetres. Check centreline bounds, closed contours, hole count and positions, and accidental overlaps or self-intersections. A visually blank clip mask does not create a laser hole.
2. Bring all parts back to assembly coordinates. Compare coincident path segments including endpoints, control points or arc parameters, allowing for reversed traversal. For equivalent curves represented differently, compare both directions using adaptive subdivision and nearest-curve distance. Use a fine numerical check such as 0.01 mm, or a tighter requested tolerance. Check all straight returns, curve junctions, and hole centres. Fix the master and re-export if a check fails. Matching overall widths or a small preview alone cannot verify a seam.
3. Check each artwork boundary against its cut path, including internal apertures. Verify PNG dimensions, transparency and page placement. Inspect the rendered proof for clipped text, font substitution, poor contrast, and misplaced QR blocks. When import trouble is reported, first check aspect lock, physical units, page versus object bounds, stroke-inclusive size, transforms and auto-centering. Export explicit absolute paths if the target software handles transforms inconsistently.
4. Deliver the cut SVGs, editable print SVGs, print images, and assembly proof as applicable. State finished dimensions, layer order, a repeatable alignment datum, assumed sizes, bleed, QR status and any unverified checks. Distinguish verified digital coincidence from physical fit, which depends on the cutter, material, kerf and print scaling. When a physical tolerance is critical, specify a measurable first-article check at full scale.
