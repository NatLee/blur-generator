[Back to the README](../README.md)

# Blur types and depth

The examples use the sample images in [`docs/images/`](images/).
Run them from the root of a clone of this repository, or point them at your own images.

```bash
blurgenerator --type lens --input ./docs/images/readme/sample.jpg --output lens.jpg
```

```python
import cv2
from blurgenerator import lens_blur

img = cv2.imread('./docs/images/readme/sample.jpg')
result = lens_blur(img, radius=5, components=4, exposure_gamma=2)
cv2.imwrite('./lens.jpg', result)
```

Both write the same picture: the Python call spells out the defaults the command uses.

## The three blur types

| Original | Motion |
|:---:|:---:|
| ![original photo](images/readme/sample.jpg) | ![motion blur](images/readme/gallery-motion.jpg) |
| **Lens** | **Gaussian** |
| ![lens blur](images/readme/gallery-lens.jpg) | ![gaussian blur](images/readme/gallery-gaussian.jpg) |

These pictures were made with these commands:

```bash
blurgenerator --type motion --motion_blur_size 25 --input ./docs/images/readme/sample.jpg --output motion.jpg
blurgenerator --type lens --lens_radius 8 --lens_exposure_gamma 5 --input ./docs/images/readme/sample.jpg --output lens.jpg
blurgenerator --type gaussian --gaussian_kernel 31 --input ./docs/images/readme/sample.jpg --output gaussian.jpg
```

The same in Python:

```python
import cv2
from blurgenerator import motion_blur, lens_blur, gaussian_blur

img = cv2.imread('./docs/images/readme/sample.jpg')
cv2.imwrite('./motion.jpg', motion_blur(img, size=25, angle=30))
cv2.imwrite('./lens.jpg', lens_blur(img, radius=8, components=4, exposure_gamma=5))
cv2.imwrite('./gaussian.jpg', gaussian_blur(img, 31))
```

- **Motion blur** smears the image along a straight line, as if the camera moved: `size` is the length in
  pixels and `angle` the direction in degrees.
- **Lens blur** imitates an out-of-focus lens: bright spots turn into round discs. `radius` is the size of
  the disc and `exposure_gamma` how much highlights bloom. It follows
  [Circularly symmetric convolution and lens blur](http://yehar.com/blog/?p=1495).
- **Gaussian blur** is a plain soft blur. With the default `sigma=5`, kernels wider than about 31 pixels look
  the same; pass `sigma=0` to let the kernel size set the strength.

### Decimal lens radii

A decimal `radius` gives a disc between the two whole sizes around it. Here one bright pixel goes through
`lens_blur()` with its other settings left at the defaults, enlarged 10 times so that every pixel shows:

| `radius=2` | `radius=2.5` | `radius=3` |
|:---:|:---:|:---:|
| ![a small disc](images/readme/lens-radius-2.png) | ![a medium disc](images/readme/lens-radius-2.5.png) | ![a larger, rounder disc](images/readme/lens-radius-3.png) |

Up to 1.2.0 a decimal radius blurred exactly like the next whole number: 2.5 gave the picture of 3.
Whole radii give exactly the same result as before.

## Blur by depth

A depth map is a grayscale image, the same size as the photo, whose values (0-255) say how far away each
pixel is. The depth map tells Blur Generator how much to blur each part of the image: it splits the depth
values into layers (`num_layers`) and blurs each layer by its own amount, from `min_blur` at depth 0 to
`max_blur` at depth 255. This feature started with
[issue #1](https://github.com/NatLee/blur-generator/issues/1).

| Photo | Depth map (brighter is nearer) |
|:---:|:---:|
| ![photo of a cave](images/readme/depth-photo.jpg) | ![depth map](images/readme/depth-map.jpg) |

In this depth map nearer things are brighter, so the blur grows towards the camera: the rocks in front get
blurry and the far end of the cave stays sharp.

| Motion | Lens | Gaussian |
|:---:|:---:|:---:|
| ![motion blur with depth map](images/readme/depth-motion.jpg) | ![lens blur with depth map](images/readme/depth-lens.jpg) | ![gaussian blur with depth map](images/readme/depth-gaussian.jpg) |

```bash
blurgenerator --type motion --input ./docs/images/depth-test.jpg --input_depth_map ./docs/images/depth-map-test.png --depth_max_blur 50 --output depth-motion.png
blurgenerator --type lens --input ./docs/images/depth-test.jpg --input_depth_map ./docs/images/depth-map-test.png --depth_max_blur 40 --output depth-lens.png
blurgenerator --type gaussian --input ./docs/images/depth-test.jpg --input_depth_map ./docs/images/depth-map-test.png --depth_max_blur 50 --output depth-gaussian.png
```

```python
import cv2
from blurgenerator import lens_blur_with_depth_map

img = cv2.imread('./docs/images/depth-test.jpg')
depth_map = cv2.imread('./docs/images/depth-map-test.png')
result = lens_blur_with_depth_map(img, depth_map, components=4, exposure_gamma=2, max_blur=40)
cv2.imwrite('./depth-lens.png', result)
```

`motion_blur_with_depth_map` and `gaussian_blur_with_depth_map` work the same way. Want it the other way
round, sharp in front and blurry behind? Swap the two values (`min_blur=40, max_blur=1`) or invert the depth
map (`255 - depth_map`).

### Focus on a depth (depth of field)

A real camera keeps one distance sharp and blurs both what is closer and what is farther away. Pick that
distance with `focus` (a depth value from 0 to 255) or with `focus_point` (a pixel of the depth map whose
depth you want sharp), and optionally keep a whole band of depths sharp with `focus_range`.
This answers [issue #5](https://github.com/NatLee/blur-generator/issues/5).

| Default: blur grows with depth | `focus_point=(480, 1150), focus_range=20` |
|:---:|:---:|
| ![lens blur without focus: the rocks in front are blurred](images/readme/depth-lens.jpg) | ![lens blur focused on the rocks: the rocks are sharp, the cave behind them and the floor in front are blurred](images/readme/focus-rocks.jpg) |

On the right the pile of rocks (depth 179 at pixel 480, 1150) is sharp. The cave behind it and the floor
and ceiling in front of it are blurred, more the further their depth is from 179.

```bash
blurgenerator --type lens --input ./docs/images/depth-test.jpg --input_depth_map ./docs/images/depth-map-test.png --depth_max_blur 40 --depth_focus_point 480 1150 --depth_focus_range 20 --output focus.png
```

```python
import cv2
from blurgenerator import lens_blur_with_depth_map

img = cv2.imread('./docs/images/depth-test.jpg')
depth_map = cv2.imread('./docs/images/depth-map-test.png')
result = lens_blur_with_depth_map(img, depth_map, components=4, exposure_gamma=2, max_blur=40,
                                  focus_point=(480, 1150), focus_range=20)
# Same as focus=179, the depth of that pixel.
cv2.imwrite('./focus.png', result)
```

How much each depth is blurred, on a checkerboard with a depth map that goes from 0 on the left to 255 on
the right:

| | Depth 0 on the left, 255 on the right |
|---|:---:|
| Depth map | ![depth gradient](images/readme/strip-depth.png) |
| Default | ![blur grows from left to right](images/readme/strip-default.png) |
| `focus=128, focus_range=40` | ![sharp in the middle, blurred towards both ends](images/readme/strip-focus.png) |

The rules with a focus:

- Depths within `focus_range / 2` of `focus` are not blurred at all (`focus_range=10` around 50 keeps 45-55
  sharp).
- Just outside that band the blur is about `min_blur`. It grows with the distance from the band and reaches
  `max_blur` at whichever end of the 0-255 scale is farther away.
- A depth in front of the band and one behind it at the same distance get the same blur.
- Without `focus`, `focus_point` and `focus_range` the result is exactly what it was before these options
  existed.
