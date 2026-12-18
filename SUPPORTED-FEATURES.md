# SolidCraft Frame Tools · Field testing

This guide covers Frame Cut List 0.6.11 and Frame Workshop 0.2.11. [Return to the quick start](README.md).

## From model to workshop

1. Show the parts required for the job. Open **Weldments → Frame Cut List** and choose **Refresh visible members**. Check the quantities, material summary and any hidden, excluded, skipped or review counts.
2. Choose **Label members** to put saw references on the model. Open **Laser parts** for a separate list and its own label controls.
3. Keep the same parts visible. Open **Weldments → Frame Workshop** for the PDF or **File → Export** for the PDF and CSV options.
4. After any model or visibility change, refresh the lists, regenerate labels and export again. References can change when the groups change.

**Before cutting**, reconcile the list with the model and approved drawings. Check lengths, end orientation and all review items. Supply detailed drawings for copes and other operations that the schedule cannot describe.

## Saw list

The saw list uses visible SolidCraft frame members and measures their geometry. Browser names can be out of date after a profile change. A similarly shaped imported solid or ordinary extrusion may be skipped if it has no frame-member history.

### Sections

The examples below come from the regression models. They illustrate the dimensions in millimetres and are not minimum or maximum sizes. There is no verified size range for every profile and end combination.

| Section | Example | How to read it |
| --- | --- | --- |
| SHS · square hollow section | 40 × 40 × 3 R6 | Outside dimensions, wall, outside corner radius |
| RHS · rectangular hollow section | 80 × 40 × 3 R6 | Outside dimensions, wall, outside corner radius |
| CHS · circular hollow section | Ø42.4 × 3.2 | Outside diameter and wall |
| EA · equal angle | 50 × 50 × 5 | Legs and thickness |
| UA · unequal angle | 50 × 75 × 5 | Legs and thickness |
| Flat bar | 40 × 10 | Width and thickness |
| Solid round bar | Ø20 | Diameter |
| Channel | 100 × 50 W6 F8 | Depth, flange width, web and flange thicknesses |
| I-beam | 100 × 50 W4.5 F7 | Depth, flange width, web and flange thicknesses |

### Lengths, ends and secondary work

- **Length** is the longest overall extent along the member axis. For a mitred frame, use the outside tips. A 1000 × 600 mm rectangle with four opposed mitres gives two 1000 mm cuts and two 600 mm cuts, totalling 3200 mm.
- **Material totals** are net measured lengths by section. Allow separately for saw kerf, trimming, waste and stock lengths. The plug-ins do not optimise bar nesting.
- **End A and End B** use 90° for a square end. Check the angle convention on the saw. Recognised cuts include single, parallel and opposed mitres. RHS cuts across different faces stay separate even when the length and angles match.
- **Orientation** matters. Use the diagrams and long-face indications where available. Check angle toes, channel webs and flange positions against the drawing. Recognised perpendicular SHS mitres can show a 90° turn. Perpendicular RHS mitres require a drawing check. Arbitrary profile rotations and compound cuts are outside the verified combinations.
- **Fishmouths and copes** can retain a measured length. Centred double fishmouths on a smaller tube meeting larger rails at right angles use the actual tip-to-tip length. Each end reports its mating diameter when different from the stock. Offset or oblique mixed-diameter cuts may need manual measurement. Stepped SHS copes and other complex ends can be marked **Coped – see dwg**. No wraparound template or machining path is supplied.
- **Drilling and cut-outs** are secondary operations. Where recognised, the list retains the stock length and flags affected quantities. Pieces in one saw group may need different work after sawing. Use drawings for hole positions and cut-out details. Cuts through several faces, radii, flanges or a web may prevent measurement.

### Reading the results

| Display | What it means | Workshop action |
| --- | --- | --- |
| S reference with a measured length | Included in quantity and net length. Identical saw cuts can share a reference. | Check the section, length, ends and notes. |
| S reference with **See drawing** | Length is included. The end treatment needs review. | For example, a 350 mm stepped SHS cope contributes 350 mm. Use the drawing to form the step. |
| R reference with **Review** and no length | The member could not be measured reliably. It contributes no length and receives no saw label. | Measure it separately and account for the missing stock before issuing the list. |
| Hidden, non-saw excluded or skipped | These bodies do not contribute to saw totals. | Check visibility and confirm that no intended member has been omitted. |

The review count includes measured pieces needing drawings as well as unmeasured members. A zero count alone cannot establish that every intended part was included.

## Laser parts and 3D labels

The separate laser panel lists recognised sheet metal, end caps, mounting plates, end plates, extension plates and gussets. For a custom extension plate, begin the body or feature name with **Extension Plate**. Recognised sheets can show flat blank dimensions and bend counts. Check the CAD profile before nesting.

- Matching plain end caps can share a reference. Plain right triangular gussets group by leg lengths and thickness regardless of rotation. Drilled, clipped or relieved gussets stay separate.
- Rectangular mounting plates group when dimensions, thickness and round through-hole patterns match after turning or flipping the whole plate. Equal hole counts and diameters alone are insufficient. A changed pitch or shifted hole that cannot be aligned keeps the plates separate.
- Detailed inspection is limited to candidates with at most 64 faces and 192 edges. More complex parts can appear as **See CAD / Review profile** and still receive an L label.
- Each labelled body gets its own 3D note, even when several bodies share one S or L reference. Show, hide and remove controls act independently on saw and laser labels. Refreshing a table alone leaves existing notes unchanged.

Laser parts stay outside the saw totals and Workshop saw exports. The laser list is a reference for preparation and checking. It does not produce nesting files.

## Frame Workshop exports

| Output | Contents |
| --- | --- |
| Frame cut list · PDF | A4 cutting schedules, end diagrams where supported, quantities, notes and optional assembly illustrations |
| Frame grouped cuts · CSV | One row per cut group with quantity and total length |
| Frame individual pieces · CSV | Individual piece identifiers such as S01-01 alongside the group reference |
| Frame material summary · CSV | Net lengths and quantities by section, review counts and overall visibility information |

PDF fields default to job **FRAME**, revision **A** and the current UK date at export. Check them before issue.

**Separate reference pages** is the default. Follow the A reference on a portrait schedule to its landscape assembly sheet. **Integrated** puts a compact view on the schedule when space allows. **No illustrations** omits assembly views. The assembly view helps locate pieces. Use the fabrication drawing for machining details.

## Limits and compatibility

- Each list accepts up to 100 visible candidates before grouping. For larger jobs, show smaller sets and keep each set's labels and exports together. References may repeat across sets.
- Above 32 measured members, the PDF omits assembly illustrations. The cutting schedule remains available.
- These packages passed automated tests on Windows with SolidCraft 0.67.1. Earlier builds worked on macOS. We welcome checks on macOS and Linux. The minimum supported version is still being tested.
