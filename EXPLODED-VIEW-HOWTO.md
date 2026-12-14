# Exploded view frames

The capstone section of `index.html` scrubs through a sequence of still
frames as you scroll. It looks for:

```
assets/seq/frame_0001.jpg … assets/seq/frame_0090.jpg
```

Four digits, zero-padded, starting at 0001. Until the folder has frames,
the page shows a dashed placeholder box instead, so nothing breaks.

**Targets:** 90 frames (60 is fine), about 1200 px wide, same camera and
background in every frame, whole set **under 5 MB**.

You need [ffmpeg](https://ffmpeg.org/download.html) for the last step on
either route. On Windows, `winget install ffmpeg` installs it.

---

## Route A: OpenSCAD (the J2 model is already parametric)

1. Drive the explode distance off `$t`, which OpenSCAD sweeps from 0 to 1
   during an animation:

   ```openscad
   gap = 40 * $t;                      // 0 mm assembled, 40 mm fully exploded
   translate([0, 0, 0 * gap]) housing();
   translate([0, 0, 1 * gap]) cycloid_disc();
   translate([0, 0, 2 * gap]) output_flange();
   ```

2. In the GUI: **View → Animate**, set *FPS* to 10 and *Steps* to 90,
   tick **Dump Pictures**. OpenSCAD writes `frame00000.png` … next to
   the `.scad` file. Set the camera and window size first; every frame
   uses them.

3. Convert and renumber into the site folder (run from the folder with
   the PNGs; check the digit count matches what OpenSCAD wrote):

   ```
   ffmpeg -i frame%05d.png -vf scale=1200:-2 -q:v 5 -start_number 1 assets/seq/frame_%04d.jpg
   ```

## Route B: SolidWorks, Inventor or Fusion

Make the explode animation in the CAD tool, save it as a video, then cut
90 frames out of it.

- **SolidWorks:** create an Exploded View, then right-click it →
  *Animate explode*, and save the animation from the Animation Controller
  (or use a Motion Study → *Save Animation*).
- **Inventor:** Presentation file (`.ipn`) with tweaks → *Video*, or
  Inventor Studio → *Render Animation*.
- **Fusion:** Animation workspace → *Auto Explode*, then *Publish Video*.

Keep the camera still and the background plain (white or the page's
paper colour). Then, with the video saved as `explode.mp4`:

```
ffmpeg -i explode.mp4 -vf "fps=90/DURATION,scale=1200:-2" -q:v 5 -frames:v 90 -start_number 1 assets/seq/frame_%04d.jpg
```

Replace `DURATION` with the video length in seconds (for a 6 s video,
`fps=90/6`).

---

## Check before you commit

- `assets/seq/` holds `frame_0001.jpg` through `frame_0090.jpg` and
  nothing else.
- Folder total is under 5 MB. If not, raise `-q:v` (5 → 7 means smaller
  files) or drop to 60 frames and change `FRAMES = 90` near the
  `EXPLODED VIEW — canvas frame scrubber` comment in `index.html`.
- Open `index.html` and scroll the capstone section: the placeholder box
  should be gone and the joint should come apart as you scroll.
