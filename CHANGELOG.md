# AutoOpenings changelog

## 0.2.2

Updated on 23 December 2026. Earlier 0.2.2 builds left the end of a wall standing in openings at T joints, crosses and where three walls end at one point, and left corners **Failed** where unjoining would open the outside corner. Install this build over them.

- **Unjoin elements when required** now resolves every Revit error that reads "Can't keep elements joined", not only one of them. When Revit offers no **Unjoin Elements** for the error, the add-in does it itself, **Unjoin Geometry** for elements joined with **Join Geometry** or **Disallow Join** at the shared end of walls joined at their ends, and cuts the opening in the same undo step. Beams crossing where two walls meet were **Failed** with the option on; they are cut now.
- At a T, a cross, or where three or more walls end at one point, **Disallow Join** ends every wall at the joint square at the end of its location line, so the end of a wall that stopped at the other walls' face reaches into the opening. That part is cut too, in the same undo step, and its row says "Includes this wall's part inside the opening in …, at their joint." A wall modelled into another wall is handled the same way.
- At a corner, **Disallow Join** ends each wall at the end of its location line, which would leave the outside corner open. The add-in extends the wall end, as dragging the end does, back to where it was while joined, then cuts the opening, all in one undo step. The amount is measured each time: 100 mm for 200 mm walls on their centre lines, more for thicker walls or location lines on the inside faces. At an angle both walls are extended. The row says how far: "Wall end at … extended 100 mm to close the corner." or "This wall and … extended 41 mm each at their joint, to close the corner."
- A wall end is never extended past where the walls were while joined. At a sharp angle it would stick out past the corner, so the walls stay joined and the row is **Failed**. A pinned wall, a wall in a group or a curved wall is not extended; the other wall at the corner is, when that closes it.
- Walls whose shape changed when they were unjoined are measured again in the same run. An opening at the end of such a wall is refitted to the new end, and its row says "Refitted: …".
- **Failed** notes start with the reason and what to do, so the **Notes** column shows them, and end with Revit's message: "Not cut: … Revit: Can't keep elements joined: …". When unjoining does not help, the row says to unjoin by hand (**Unjoin Geometry**, or **Disallow Join** at the wall end) instead of pointing to the setting.
- Result notes use Revit's terms: "Geometry unjoined from …" or "Wall end unjoined from … (Disallow Join)". The **Joined geometry** tooltip is shorter.
- The installer ZIP now holds `Install.cmd`, `Readme.pdf` and a `Components` folder. `Install.cmd` installs only DLLs that match `Components/SHA256SUMS.txt`.

## 0.2.1

- Improved opening measurements for inclined beams by retrying with simplified geometry when Revit cannot calculate the exact intersection.
- Added **Opening Settings → Joined geometry → Unjoin elements when required**. It is on by default. **Opening Results** lists the elements that were unjoined.
- Clarified failed and skipped results. Beams that run parallel to a wall point to **Set Wall Heights**.

## 0.2.0

- Added **Wall Heights**. **Check Heights** previews the offsets, and **Set Wall Heights** applies them in one undo step.
- **Height Settings** lets users choose the structural model, place the wall base on the slab or floor finish, and set the wall top below a slab or parallel beam. Offsets come from measured elevations.
- Updated the Settings and Results windows with standard Revit terminology and tooltips. **Also cut** groups the options for elements parallel to a wall or ending inside it.
- Added the EllisDon logo and version information to **About Auto Openings**.

## 0.1.2

- Added separate options to cut elements that run along a wall or end inside it. Both are off by default.
- Added a configurable **Along angle** and an optional **Largest opening width**. Openings above the width limit can be reviewed and overridden in Results.

## 0.1.1

- Added a geometry retry for exactly aligned faces and snapped opening edges close to a host edge to avoid thin strips.
- Added a prompt to reload linked models when the file on disk is newer than the loaded copy.
- Added run times to Results and a notice when model or link changes make the report stale.

## 0.1.0

- Introduced **Cut Openings**, **Check Only**, and **Results** for openings in walls, floors, roofs, and ceilings.
- Added settings for source model, clearance, scope, and host-type exclusions, with **Cut Anyway** and **Ignore** choices in Results.
- Added installer support for Revit 2025, 2026, and 2027.
