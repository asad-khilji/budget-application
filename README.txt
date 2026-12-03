MY BUDGET WEBSITE
1. Extract the ZIP.
2. Open a terminal in the extracted budget-website folder.
3. Run: python -m http.server 8000
   On Windows, try: py -m http.server 8000
4. Open http://localhost:8000 in your browser.
Alternatively open index.html directly and use Import JSON to select budget.json.
The initial $1,600 is assumed to be your starting balance before listed payments. Insurance is $500 and zakat is $100. Other amounts are unset. Current money subtracts paid expenses; left after all bills subtracts all entered expenses. Browser storage preserves changes; Download JSON exports them. A static website cannot silently overwrite the original JSON file. Replace it manually with the exported file if desired, then use Reload original JSON to replace browser data.
