# rec-static

A copy of the bryc-rec-live viewer with one addition: `index.html?data=<file>.json` renders a recommendation from a static JSON file in the same folder instead of calling the BRYC API (bare filenames only, `^[a-z0-9_-]+\.json$`).
The JSON is the decoded payload the app would return, plus two optional keys the page's shim reads: `text-patches` (small wording fixes applied to rendered text, never to the bundle) and `extras` (a Dates & To-Do tab beside Scholarships and a collapsed Sources block after the app's root); data mode also lets tile logos keep their 40px height at natural width so wordmarks stay legible.
The token path (`?token=` and `?s=`) is unchanged, so `index.html` stays diffable against bryc-rec-live; `js/main.js` is untouched.
Check locally with `python3 -m http.server` inside the site folder and open `index.html?data=niece.json`; `qa/qa.py` screenshots every state and audits text and links.
Sources for every number are in `SOURCES.md` and on the page itself; `niece.json` carries 19 school cards, the top three picks first and the rest ordered by admission odds.
