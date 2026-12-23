# Forward360

Position, orient, and publish 360° photos to Google Street View: a single photo, a whole sequence, or frames extracted from a 360° video.

**▶ Use it now: [views360.github.io/forward360](https://views360.github.io/forward360/)**. Nothing to install, and it works on computers, tablets, and phones. If you like, install it as an app: in Chrome or Edge, choose **Install app** (on Android, ⋮ › **Add to home screen** › **Install**), and it opens in its own window from its own icon.

## What it does

- **Load** a single 360° photo or a whole sequence of 360° JPGs (2:1 equirectangular), or Insta360 **.insp** photos, which are stitched into 360° JPGs in the browser (checked with the ONE X and X5).
- **Position** each photo on a satellite or street map, and drag pins to fine-tune.
- **Orient** each photo by setting its forward view, so Street View opens facing the way you were travelling. For a sequence, *Aim all at next pin* sets a starting direction for every photo in one click, and *Use this forward view for all photos* copies one forward view to the rest.
- **Check** your photos with a 360° viewer, map view cone, Street View-style arrows, and a metadata inspector.
- **Save** updated JPGs with correct GPS, heading, and 360° (GPano) tags, one at a time or as a zip.
- **Publish** straight to Google Street View, linking photos into a connected path and joining them to photos you published before. Then check, re-link, or delete them in **My Street View uploads**.
- **Check before publishing** for photos with no position, duplicates, big gaps, and strays, with a button to go to each one.
- **Compact layout:** colour-coded tool icons along the top, a menu listing every option by name, and panels you can resize by dragging.
- **Blur faces and number plates:** drag a box over each one in the viewer; the blur is added when you save or publish.
- **Fix photos already on Google:** turn or move published photos without uploading them again, one at a time or a whole walk at once.
- **Level the horizon** on leaning photos, **smooth** a wobbly GPS route, and **leave out** individual photos without removing them.
- **Correct over-vivid colour** (for example from a camera's vivid mode), with separate Sky and Sea settings, and **sharpen** fine detail, for one photo, all photos, or a whole video. Check it flat, by looking around the 360° view, or at full size.
- **Thumbnails** in the photo list, **keyboard shortcuts**, a **daily-limit check** before publishing, and your **existing Street View photos** shown on the map.
- **Nadir patch:** cover the tripod or pole at the bottom of every photo with your logo or a plain disc, previewed in the viewer.
- **Undo** any move or forward-view change (Ctrl+Z), and **save your work** as you go or as a project file to carry on later.
- **Search for a place** on the map to move a misplaced photo straight there.

Your photos stay on your device until you choose to publish them. Publishing goes straight from your browser to Google, with no server in between. See the [privacy policy](https://views360.github.io/forward360/privacy.html).

## Desktop version: 360° video + GPX

Working with a 360° video and its GPX track uses FFmpeg on your computer, so it needs the desktop version. FFmpeg is included. It can:

- **Join consecutive clips** of one recording (as the camera split it) without re-encoding.
- **Extract geotagged photos**, picking the sharpest frame near each spot and leaving out dark ones.
- **Fix a bad GPS track**: move the whole track back to where you really were, resize or turn it if your GPS made it the wrong size or angle (including a one-click fix for receivers that mix up degrees and minutes), and remove spikes and wobble automatically. Check every point on a satellite view, and remove or drag any that drifted off the path. Photos already in the app can be moved, resized, or turned the same way.
- **No GPX? Trace the route** on a satellite map while stepping through the video, pinning moments to landmarks as you go. Adjust any route with draggable points, and save it as a GPX.
- **Time a hand-drawn track** (for when the GPS failed and you drew the route in gpx.studio): the track is timed from the video, with stops found automatically from the footage and sync points you pin to landmarks.
- **Prepare a blue line for Street View**, as an optimised video and GPX pair for your preferred Street View publishing tool (or Google's [Street View Studio](https://streetviewstudio.maps.google.com/) as a fallback): re-encode the video at 0.5–7 fps (walking to driving), in real time even if it was recorded as a time-lapse, tag it as 360°, and make a GPX track that matches it second for second. The track is cleaned of repeated times and GPS spikes, resampled to one point a second, smoothed, and trimmed, which removes common causes of “Inaccurate GPS” and “Jumpy GPS” rejections. Then publish it straight from the app if you like: the video and its cleaned track are uploaded to Google, and you see Google's processing status and, if it fails, Google's exact reason.


| Your computer | Download |
|---|---|
| Windows | **[Forward360-Windows.zip](https://github.com/views360/forward360/releases/latest/download/Forward360-Windows.zip)** |
| Mac (Apple Silicon or Intel) | **[Forward360-Mac.zip](https://github.com/views360/forward360/releases/latest/download/Forward360-Mac.zip)** |

1. Unzip it into a folder of its own.
2. Make sure [Python 3.7+](https://www.python.org/downloads/) or [Node.js 14+](https://nodejs.org/) is installed. You only need one. The desktop version runs a small helper (a local web server) on your computer for video extraction and Google sign-in, and Python or Node.js is what runs it. If neither is installed, the launcher explains what to do and opens the Python download page. On Windows, select **Add python.exe to PATH** in the Python installer.
3. Double-click `Windows_Start_Forward360.bat` (Windows) or `Mac_Start_Forward360.command` (Mac). The first time, your computer may ask you to confirm running something downloaded from the internet: the included `README.txt` explains how.

The desktop version does everything the website does, plus the video tools. All downloads are on the [Releases page](https://github.com/views360/forward360/releases).

## Support

Forward360 is free. If it's useful to you, you can [buy me some juice 🧃](https://buymeacoffee.com/kelvinahill).

Found a problem or have an idea? [Open an issue](https://github.com/views360/forward360/issues).

## Licence

Forward360 is free software under the [GNU Affero General Public License v3.0](LICENSE). It uses [three.js](https://threejs.org/) (MIT), [Leaflet](https://leafletjs.com/) (BSD-2-Clause) and [JSZip](https://stuk.github.io/jszip/) (MIT), and the desktop version uses [FFmpeg](https://ffmpeg.org/). The Windows download includes FFmpeg 9.1 (LGPL v3, built by [BtbN](https://github.com/BtbN/FFmpeg-Builds)) and the Mac download includes FFmpeg 6.1.1 (GPL v3, built by [osxexperts.net](https://osxexperts.net) and [evermeet.cx](https://evermeet.cx/ffmpeg/)), unchanged, with their licences in the `FFmpeg-licence` folder; their source code is on the Releases page.

“Google”, “Street View”, and “Google Maps” are trademarks of Google LLC. Forward360 is not made or endorsed by Google.
