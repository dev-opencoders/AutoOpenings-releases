# AutoOpenings changelog

## 0.2.2

- **Unjoin elements when required** now resolves every Revit error that reads "Can't keep elements joined", not only one of them. When Revit offers no **Unjoin Elements** for the error, the add-in does it itself, **Unjoin Geometry** for elements joined with **Join Geometry** or **Disallow Join** at the shared end of two walls joined end to end, and cuts the opening in the same undo step. Beams crossing where two walls meet were **Failed** with the option on; they are cut now.
- When unjoining does not help, the **Failed** row says to unjoin by hand (**Unjoin Geometry**, or **Disallow Join** at the wall end) instead of pointing to the setting.
- Result notes use Revit's terms: "Geometry unjoined from …" or "Wall join disallowed at the end shared with …". The **Joined geometry** tooltip is shorter.
- The installer ZIP now holds `Install.cmd`, `Readme.pdf` and a `Components` folder, as bimED does. `Install.cmd` installs only DLLs that match `Components/SHA256SUMS.txt`.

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
