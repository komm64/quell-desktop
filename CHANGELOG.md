# Changelog

## 0.4.2-demo (not released yet)

- Lighter on the GPU: the filter's GPU time per frame is about a third lower (4.77 ms to 3.16 ms median on our test clip). This change on its own leaves the filtered picture as it was.
- A brief change in screen size no longer restarts the filter's history, so suppression carries on through it.
- When flashing keeps stopping and starting, Quell now eases off more slowly between bursts, so the filter switches on and off less often.

## 0.4.1-demo (2026-12-04)

- Tray menu: "Supporters..." lists the people supporting komm64's work.
- README and page wording: Quell aims to leave the picture unchanged and tries to keep flashing under its own limit; it does not always succeed. Not a medical device.

## 0.4.0-demo (2026-12-04)

First public demo.

- Filters the whole primary screen in real time; the display runs at 60 Hz while Quell is on.
- Pause (Ctrl+Alt+P) and side-by-side RAW / AFTER view (Ctrl+Alt+C); only one of the two is active at a time.
- Windows that block screen capture are shown unfiltered inside a red NOT FILTERED frame.
- Overlay graph shows RAW and AFTER flash scores and the suppression strength.
