# Bug report

Filed as https://issues.chromium.org/issues/592297837.

---

**Title:** Android: after using Chrome on an external display, pages on the phone render at 120% (devicePixelRatio ×1.2) until Chrome is force-stopped

**Chrome:** 158.0.8127.44
**OS:** Android 17.0.0
**Device:** Pixel 11 Pro Fold (unfolded)
**External displays:** Samsung Odyssey G9 G95C (49-inch DQHD 240 Hz curved monitor), connected by USB-C to a dock, then HDMI to the monitor; also a NexDock Lapdock, connected directly by USB-C
**Test page:** https://wpwoodjr.github.io/chrome-scale-repro/ (source: https://github.com/wpwoodjr/chrome-scale-repro)

**Steps to reproduce**
1. On the phone, open the test page in Chrome, full screen. It reports `devicePixelRatio` 2.4375, and `innerWidth` = `screen.width` = 883.
2. Connect the phone to an external monitor and use Chrome on the monitor.
3. Return Chrome to the phone's own screen and reload the page.

**Expected:** the same as step 1: `devicePixelRatio` 2.4375, the page 883 CSS px wide.

**Actual:** pages are drawn 20% larger until Chrome is force-stopped:
- `devicePixelRatio` is 2.925 (2.4375 × 1.2), and the resolution media query agrees.
- `innerWidth` is 735 (883 ÷ 1.2).
- `screen.width` and `outerWidth` are still 883.
- `visualViewport.scale` is 1, so it isn't pinch zoom.
- Chrome's zoom (⋮ → Zoom) shows 100% while the page measures 120% (screenshot attached).

The test page's two circles, each `screen.width / 2` across, should meet at the middle of the screen. Instead they overflow it by 148 CSS px.

**Readings** (from the test page; full text in readings.txt):

| Time | State | DPR | screen.width | innerWidth | outerWidth |
|---|---|---|---|---|---|
| 08:44:23 | before using the monitor | 2.4375 | 883 | 883 | 883 |
| 08:45:01 | Chrome on the monitor (windowed) | 1.32 | 3128 | 969 | 1164 |
| 08:45:36 | back on the phone's screen | **2.925** | 883 | **735** | 883 |
| 08:46:51 | after force-stopping Chrome | 2.4375 | 883 | 883 | 883 |
| 09:18:23 | after using Chrome on a NexDock Lapdock (phone in portrait) | **2.925** | 852 | **709** | 852 |

**Analysis:** on the monitor, `outerWidth ÷ innerWidth` was already 1.2 (1164 ÷ 969), at a DPR of 1.32. Chrome seems to apply a 120% scale factor while on the external display. That factor isn't the user's zoom level, since zoom shows 100%, and it isn't reset when Chrome returns to the built-in screen. On the phone the same 1.2 appears as `outerWidth ÷ innerWidth` = 883 ÷ 735.

**Also reproduces** after using Chrome on a NexDock Lapdock (above: the same ×1.2, with the phone in portrait, so it isn't one monitor or one orientation) and on a Googlebook's display.

**Workaround:** force-stop Chrome (Settings → Apps → Chrome → Force stop).

**Attachments:**
1. `screenshots/3-stuck-zoom-100.png`: Chrome's Zoom menu at 100% over the test page in the stuck state.
2. `screenshots/2-stuck.png`: the test page in the stuck state.
3. `screenshots/1-normal.png`: the test page in the normal state.
4. `index.html` (the test page).

## Screenshots

Cropped below Chrome's address bar.

**Stuck, with Chrome's Zoom menu showing 100%:**

![Stuck, Zoom at 100%](screenshots/3-stuck-zoom-100.png)

**Stuck:** the circles touch 74 CSS px right of the middle and run 148 px off the screen.

![Stuck](screenshots/2-stuck.png)

**Normal:** the circles touch at the middle and fill the screen.

![Normal](screenshots/1-normal.png)
