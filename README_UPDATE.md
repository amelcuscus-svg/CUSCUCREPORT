CUSCUS REPORT CENTER - UPDATE COLLABORATION + LANGUAGE

Files to replace in the ROOT of the GitHub repository:
- index.html
- sw.js

Keep manifest.webmanifest and icons/ as they are.

Added:
- Cooperation information per creator: start/end date, products sent, SOW, multiple PIC entries.
- Cooperation details are saved with creator data in this browser's localStorage.
- Spreadsheet CSV export includes all report links plus cooperation metadata columns.
- Language selector: Indonesian, English, Mandarin; core interface and collaboration form labels are translated.
- Service worker cache version bumped to v6.

Important:
This version continues to use localStorage. It does not synchronize data across different devices/browsers. Supabase integration is still required for shared team-wide data.
