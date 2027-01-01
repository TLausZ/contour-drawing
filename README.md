# Contour Drawing

Generates geodesic contour lines from an image: a fast marching method solves
the Eikonal equation from one or more source points, travelling fast through
bright image regions and slowly through dark ones. The isolines of the
resulting distance map form a contour drawing, exported as SVG for pen
plotters or as PNG/WebP for print and screen. A third mode draws the image as
one single closed line that grows from a start point and fills the image by
differential growth.

![Example: Andy Warhol as a contour drawing](example/warhol.svg)

The same portrait in difference mode: contours of the difference between the
distance maps of two source-point sets.

![Example: difference mode](example/warhol-difference.svg)

And as a single line, using differential growth: one closed loop grows from the image center, repels
itself and keeps a strand spacing that follows the brightness, so dark
regions pack more line. The loop never crosses itself, a plotter draws it in
one stroke without lifting the pen. Generated in the web app with dark
spacing 0.5, bright spacing 3, line width 0.8 and compute size 500.

![Example: single line mode](example/warhol-line.svg)

Example image: [Andy Warhol, 1975](https://commons.wikimedia.org/wiki/File:Andy_Warhol1975.jpg), public domain, Wikimedia Commons.

## Web app

![Demo of the web app](demo-10fps.webp)

The app runs entirely in the browser, with no server and no dependencies:
**[tlausz.github.io/contour-drawing](https://tlausz.github.io/contour-drawing/)** —
or simply open `index.html` locally. The Warhol portrait is embedded in the
file and preloaded as a demo image on startup.

- Load your own image via drag & drop or "load image"; "example" reloads the
  Warhol portrait
- HEIC photos work too. Browsers that cannot decode them (all except Safari)
  load the bundled [heic-to](https://github.com/hoppergee/heic-to) decoder on
  first use, so keep the `vendor` folder next to `index.html`
- Three drawing modes: fast marching (geodesic contours, as in the CLI),
  difference (interference pattern between two source-point sets, points
  alternate between the sets) and single line (differential growth, one closed line that never
  crosses itself, see below)
- Click on the image to set a source point, drag to move it, click a point to
  delete it. Without points the computation starts at the image center
- Sliders for contour count, gamma, dark boost, bright cut, blur, line width
  and compute size; every change recomputes automatically
- A blend dropdown (off, soft, medium, strong) controls how softly the fronts
  of several source points merge and how much the distance map is smoothed
  against zigzag in dark regions; corresponds to `--merge` and `--smooth` in
  the CLI (not used in single line mode)
- Single line mode grows a small loop from the start point (the one source
  point, or the image center). The line repels itself and keeps a spacing
  that follows the brightness: "dark spacing" and "bright spacing" set the
  distance between neighbouring strands in the darkest and brightest areas,
  in percent of the long image edge. Smaller values mean more line and a
  longer growth. The preview shows the growth live; the status line reports
  the step and point count, and a download during growth saves the current
  state with the step in the file name
- A draggable divider over the preview compares both sides: left the
  preprocessed source (blur, gamma, dark boost and bright cut are visible
  there), right the contour result
- A mask panel (tab on the left) clips the lines to a shape: ellipse,
  rectangle (both movable, resizable, rotatable) or a lasso polygon, with an
  invert switch. The lines are trimmed geometrically, so the downloaded SVG
  contains only the cut paths
- "download svg" saves the result as plain black lines, "python script" the
  CLI original. A paper dropdown (A0 to A5, ANSI C to E, Tabloid, Legal,
  Letter, Half Letter) writes the SVG in millimetres with a 10 mm margin,
  orientation follows the image; "none" keeps the raw pixel size

## CLI (Python)

The original script computes at full resolution and offers the same
parameters:

```
pip install numpy scikit-image matplotlib
python3 contour-drawing.py input.jpg -o output.svg
```

The example above was generated with:

```
python3 contour-drawing.py example/warhol.jpg -o example/warhol.svg \
  --scale 0.5 --num 60 --dark-boost 1.8 --bright-cut 0.75 --blur 1.5 --min 12
```

| Parameter | Default | Effect |
|---|---|---|
| `--mode` | fmm | fmm: geodesic contours; diff: difference of two point sets |
| `--source x,y` | image center | source point, may be given multiple times; in diff mode points alternate between set A and set B |
| `--num` | 30 | number of contour levels |
| `--min` | 10 | minimum points per contour (filters noise) |
| `--gamma` | 1.0 | gamma correction |
| `--dark-boost` | 1.0 | above 1: more lines in dark regions |
| `--bright-cut` | 1.0 | below 1: fewer lines in bright regions |
| `--blur` | 0.0 | Gaussian blur sigma |
| `--merge` | 2.0 | soft-min blend width between the fronts of several source points, in contour spacings; 0 keeps the sharp crease |
| `--smooth` | 1.5 | Gaussian blur sigma on the distance map, removes zigzag in dense dark regions |
| `--scale` | 1.0 | input image scale factor |
| `--thickness` | 1.0 | line width |
| `--color` / `--bg` | black / white | line and background color |

The web app ports the same algorithm to JavaScript (fast marching with a
binary heap, contours via marching squares) and computes on a downscaled
version of the image to stay interactive. For full-resolution plotter output
the Python script is the better choice. Single line mode exists only in the
web app.

## License

MIT, see [LICENSE](LICENSE). The bundled HEIC decoder `vendor/heic-to` (1.6.7) is
LGPL-3.0, see [its license](vendor/heic-to/LICENSE).
