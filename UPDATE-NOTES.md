# Islamic Life — ZIP Update Notes

## What changed
1. Added `provided-home-design.html`, containing the HTML supplied by the user.
2. Kept `theme-preview-v2.html` and all existing application files.
3. Updated `sw.js` cache version to `islamic-life-shell-v4.1.1` and added the new preview file to the offline shell cache.
4. Updated `README.md` with the new file and its purpose.

## What was intentionally preserved
- The production `index.html` and existing app features.
- The approved five-item app navigation and existing madrasa/Quran/settings flows.
- Existing manifest, icons, Capacitor configuration, and developer page.

## Important
The supplied HTML is a standalone visual preview. Its sample buttons/tiles are not connected to the production app's feature handlers. It is included separately so the preview can be opened without replacing the working app.
