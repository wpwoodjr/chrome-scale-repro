# Chrome scale repro

Chromium issue: https://issues.chromium.org/issues/592297837 (report text in [REPORT.md](REPORT.md)).

A test page for a Chromium bug: after an Android phone is connected to an external monitor (or a Googlebook) and Chrome is used there, Chrome on the phone renders pages about 20% larger. `devicePixelRatio` is 1.2 times what it was (2.4375 → 2.925 on the test phone) and the page is narrower (`innerWidth` 883 → 735 CSS px), while `screen.width` and `outerWidth` stay 883: it looks like a 120% page zoom, though Chrome's zoom shows 100%. Force-stopping Chrome puts it right.

Open `index.html` in Chrome on the phone before and after connecting the display. It shows the live readings, a verdict (a full-screen window should be as wide as the screen), a CSS-pixel ruler, a side-by-side size comparison, and a history of readings with a button to copy everything for the report.

The page only reads what the browser reports and sends nothing anywhere. Its readings are kept in the browser's local storage.
