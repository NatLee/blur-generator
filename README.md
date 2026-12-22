# Blur Generator

![Blur Generator — original, motion, lens and Gaussian examples](docs/images/readme/cover.png)

[![PyPI version](https://img.shields.io/pypi/v/BlurGenerator.svg)](https://pypi.org/project/BlurGenerator/)
[![Python versions](https://img.shields.io/pypi/pyversions/BlurGenerator.svg)](https://pypi.org/project/BlurGenerator/)
[![Test](https://github.com/NatLee/blur-generator/actions/workflows/test.yml/badge.svg)](https://github.com/NatLee/blur-generator/actions/workflows/test.yml)
[![License](https://img.shields.io/pypi/l/BlurGenerator.svg)](LICENSE)
[![Downloads](https://img.shields.io/pypi/dm/BlurGenerator.svg)](https://pypistats.org/packages/blurgenerator)

Blur Generator adds **motion**, **lens** (bokeh) or **Gaussian** blur to images, from Python or from the command line. Give it a depth map and it blurs every part of a photo by how far away it is, so you can keep one distance sharp and blur what lies in front of and behind it, like a real camera.

Use it to make training data for blur detection or deblurring models (see [simply-blur-detector](https://github.com/NatLee/simply-blur-detector)), or just to fake a portrait mode.

## Quick start

```bash
pip install BlurGenerator
```

From the command line:

```bash
blurgenerator --type lens --input photo.jpg --output lens.jpg
```

From Python:

```python
import cv2
from blurgenerator import motion_blur, lens_blur, gaussian_blur

img = cv2.imread('./photo.jpg')
cv2.imwrite('./motion.jpg', motion_blur(img, size=25, angle=30))
cv2.imwrite('./lens.jpg', lens_blur(img, radius=5, components=4, exposure_gamma=2))
cv2.imwrite('./gaussian.jpg', gaussian_blur(img, 31))
```

It needs Python 3.7 or newer and brings NumPy and the headless build of OpenCV.

> **Already have `opencv-python`, or upgrading from 1.2.0 or earlier?** The two OpenCV builds get in each other's way. [Keep only one of them](docs/installation.md).

## Blur by depth

A depth map is a grayscale image that says how far away each pixel is. Blur Generator uses it to decide how much to blur each part of the photo:

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/readme/depth-photo.jpg" alt="Photo of a cave with rocks in front" width="100%">
      <br><b>Photo</b><br>The original
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/readme/depth-map.jpg" alt="Depth map of the cave" width="100%">
      <br><b>Depth map</b><br>Brighter is nearer
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/readme/focus-rocks.jpg" alt="Lens blur focused on the rocks: the rocks are sharp, the cave behind them and the floor in front are blurred" width="100%">
      <br><b>Focus on the rocks</b><br>Sharp rocks, blurred cave and floor
    </td>
  </tr>
</table>

```python
import cv2
from blurgenerator import lens_blur_with_depth_map

img = cv2.imread('./docs/images/depth-test.jpg')
depth_map = cv2.imread('./docs/images/depth-map-test.png')
result = lens_blur_with_depth_map(img, depth_map, components=4, exposure_gamma=2, max_blur=40,
                                  focus_point=(480, 1150), focus_range=20)
cv2.imwrite('./focus.png', result)
```

That is the "focus on the rocks" picture; both files are in [`docs/images/`](docs/images/). Leave out the two `focus` arguments and the blur simply grows with the depth value.

## Documentation

| Document | What's in it |
|---|---|
| [Blur types and depth](docs/usage.md) | What each blur does, every example command, decimal radii, how focus works |
| [Command line and Python API](docs/reference.md) | All options, arguments, defaults and exit codes |
| [The maths](docs/maths.md) | The formulas behind each blur, checked against the code by a test |
| [Installation and OpenCV](docs/installation.md) | Headless or full OpenCV, and slim Docker images |
| [Development](docs/development.md) | Tests, and how the pictures are made |

## Contributor

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

## Reference

- [Circularly symmetric convolution and lens blur](http://yehar.com/blog/?p=1495)

## License

[MIT](LICENSE)
