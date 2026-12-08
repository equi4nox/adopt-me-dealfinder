DealFinder 2.0 — GitHub Pages package

WHAT CHANGED
- Removed invented demo prices, values, purchases and demand.
- Added JSON import/export and a downloadable data template.
- Added Best Deals, Value Comparison, and multi-pet Calculator tabs.
- Shows source status and last-checked timestamps when provided.
- Keeps StarPets USD prices separate from Elvebredd and AMVGG community scales.

IMPORTANT
This version does NOT yet connect to StarPets, Elvebredd or AMVGG automatically.
It only displays observations you import. No official/approved live feed has been
configured. Do not mark a source as live until its authorized feed is implemented
and tested. Never put private API credentials in this public HTML file.

DATA FORMAT
Each imported JSON record should be an object with a pet name:
{
  "pet": "Example pet",
  "variant": "No Potion",
  "starpetsUsd": 1.25,
  "elvebredd": 100,
  "amvgg": 95,
  "purchases": 12,
  "demand": "High",
  "demandScore": 80,
  "lastChecked": "2026-12-08T00:00:00Z",
  "sourceStatus": "Manual observation"
}
Use null or omit a field if the value is unavailable. Values are examples of
FORMAT ONLY, not actual pet values.

HOW TO UPDATE GITHUB
1. Open your repository's Code tab.
2. Upload/replace index.html from this package.
3. Commit changes to main.
4. GitHub Pages will redeploy automatically.
5. Refresh the public site after the deployment completes.

Imported records are stored in the browser's local storage. Each visitor's data
is local to their own browser; imports do not automatically update other visitors.
