# BLAZE 4.1.12

UI fixes:
- HyperFlow pack breakdown retail price field widened so typed values are readable.
- Profile menu now closes when clicking outside it.
- Workspace switcher now closes when clicking outside it.
- RTL logical positioning: the profile menu and workspace button no longer overlap, and the workspace control follows the rail direction.
- LTR regression fixed: the profile popover is no longer clipped, the Main workspace button is back at bottom-right, and numpad 1–9 duplicate selection is restored.
- Global update notice on every authenticated page with **Update now** / **Later**; it does not auto-apply.
- A check-only update no longer leaves the status stuck on “Update in progress”.

POS safety:
- A duplicate-barcode result keeps the ambiguous barcode and the product choices visible.
- Scanning again while the choice is unresolved is rejected with a warning instead of leaving the next scan stuck.
- Choosing an option, pressing Escape, or clearing the search resumes scanning.

Updater:
- External/managed-false installations can report their database schema version, so updates are not refused with `schema version unavailable`.

Built from the 4.1.11 application payload with the new frontend assets.
Source marker: `REAL-App-20261216-fixes2`.
