# WinShot

*Every session is a WinShot.*

One text box in, a one-page D20 fantasy one-shot out. Every one-shot hides a doom and can continue as a 5-session branching campaign: Success, Mixed (the DM picks one of 3 costs) or Failure seeds the next session.

- Single static page, no backend or build step. Installable and works offline (PWA).
- Deterministic: the code (e.g. `WS1-L5P4-SWP-GRM-INV-7Q2K.S.M2`) and the URL reproduce the exact result, including the campaign path.
- Code anatomy: `WS<table version>-L<level>P<party>[X=no level up][S=standalone]-<biome>-<tone>-<archetype>-<variant>[.outcomes]`

## Tables are versioned
Changing any table changes what existing codes generate. Once v1 is public, treat its tables as frozen: put new or edited content in a v2 table set and bump `VER`, keeping the v1 tables so old links still resolve.

## Hosting
GitHub Pages: Settings, then Pages, then deploy from the `main` branch, root folder. When shipping changes, bump `CACHE` in `sw.js`.
