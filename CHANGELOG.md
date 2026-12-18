# AutoOpenings changelog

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
