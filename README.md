# Chrome scale repro

A test page for a Chromium bug: after an Android phone is connected to an external monitor (or a Googlebook) and Chrome is used there, Chrome on the phone keeps the other display's scale. Pages are drawn about 20% larger, `devicePixelRatio` changes (2.4375 → 2.925 on the test phone) and the window is reported narrower (883 → 735 CSS px), while `screen.width` stays 883. Force-stopping Chrome puts it right.

Open `index.html` in Chrome on the phone before and after connecting the display. It shows the live readings, a verdict (a full-screen window should be as wide as the screen), a CSS-pixel ruler, a side-by-side size comparison, and a history of readings with a button to copy everything for the report.

The page only reads what the browser reports and sends nothing anywhere. Its readings are kept in the browser's local storage.
