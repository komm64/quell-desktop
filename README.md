# Quell Desktop (Demo)

An experimental Windows app that sits over your whole primary screen and
attempts to reduce rapid flashes and saturated-red flashes in videos,
browsers and games, in real time.

When nothing is flashing, it aims to leave the picture as it is. When the
picture would flash too much, it tries to smooth the change over time to
keep it under its own limit, based on its own reading of the WCAG 2.2
flash thresholds. It does not always succeed; see [Important](#important).

**Quell Desktop is not a medical device and is not certified against any
standard. If you have photosensitive epilepsy, do not rely on it.**

## Download

- itch.io: https://komm64.itch.io/quell-desktop
- GitHub: [Releases](https://github.com/komm64/quell-desktop/releases)

This repository holds the documentation, releases and issue tracker for
Quell Desktop. The source code is not published.

## Start
Unzip the folder anywhere and run QuellDesktop.exe. There is no installer.

The exe is not code-signed, so Windows SmartScreen may show "Windows
protected your PC". Choose "More info", then "Run anyway".

## Controls
| Keys | Action |
|---|---|
| Ctrl+Alt+P | pause / resume |
| Ctrl+Alt+C | side-by-side RAW / AFTER view |
| Ctrl+Alt+Q | quit |

All three are also in the tray icon menu.
The tray menu also lists the people supporting komm64's work
(Supporters...).

## Requirements and limits
- 64-bit Windows 11 and a dedicated GPU. Tested on RTX 2060 class and up.
- The display is switched to 60 Hz while Quell runs. The original rate is
  restored on exit.
- Primary monitor only, SDR only.
- Exclusive fullscreen, DRM or anti-cheat protected content, and rotated
  displays are not handled.
- A window that blocks screen capture (some payment screens do) is shown
  as it is, without filtering, inside a red frame marked NOT FILTERED.
  Protected video (DRM) is shown black; pause Quell to view it unfiltered.
- Can add a small delay or occasional hitches.

## Privacy
Quell Desktop does not connect to the network itself; the
quell.komm64.com link on the overlay opens your browser only if you click
it. It sends no telemetry and writes no files or registry settings. The 60 Hz display change is temporary and is
not saved.

## Reporting problems

Please open an [issue](https://github.com/komm64/quell-desktop/issues).
Include your Windows version, GPU, display refresh rate, and what was on
screen. Do not attach recordings of flashing content.

## Uninstall
Quit Quell Desktop and delete the folder.

## Important
These statements apply to all Quell software.

- Quell software is not a medical device. It is not intended to diagnose,
  prevent, treat or mitigate photosensitive epilepsy or any other
  condition, and has not been evaluated or approved by any regulatory
  authority.
- Because of bugs or malfunctions, Quell software may fail to reduce
  flashing, may make flashing worse, or may itself cause flashing, flicker
  or sudden changes in the picture, including where the original content
  has none (for example when it starts, stops, or recovers from an error).
- Depending on your PC and its setup (GPU, drivers, display, other
  software), Quell software may not work correctly or at all, and may cause
  the problems described above.
- Quell software has not been certified by, and does not comply with, any
  standard or test.
- Quell software uses its own detection criteria, which differ from other
  tools such as IRIS or the Harding FPA test. Content shown through Quell
  software may fail those tools. (IRIS and Harding FPA are trademarks of
  their respective owners, who are not affiliated with and do not endorse
  Quell software.)
- If you have a history of seizures or epilepsy, or are concerned, do not
  rely on Quell software: consult a doctor and avoid flashing content. If
  you feel dizziness, altered vision, eye or muscle twitching,
  disorientation or any discomfort, stop at once and seek medical advice.
- Minors should use Quell software only with the consent and supervision
  of a parent or guardian.
- Quell software is provided "as is", without warranty of any kind,
  express or implied, including fitness for a particular purpose. To the
  maximum extent permitted by applicable law, the author is not liable for
  any damage or loss arising from its use.

More: https://quell.komm64.com

License: see [LICENSE](LICENSE).
