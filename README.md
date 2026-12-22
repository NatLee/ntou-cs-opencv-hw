<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <img src="docs/images/hero-light.png" alt="Overview of the seven programs: text (TextDetection with a webcam, TextDetection4Ways on TEST.jpg, TextDetectionUsingProfile on 7.jpg), breathing (two neckline detectors) and heart rate (heartbeats and FaceAndHeartbeatDetection), all built with CMake against OpenCV 3.2.">
  </picture>
</p>

Seven small C++ programs written with [OpenCV](https://opencv.org/) for a group homework at National Taiwan Ocean University (NTOU), Department of Computer Science and Engineering, between April and June 2016. The commit history shows four authors: Nat (NatLee), WenShihKen, FinianWu and 張語航.

They try three things: reading text in an image, counting breaths by watching the neckline on a webcam, and estimating a heart rate from the colour of skin. If you are curious how far you get with thresholds and pixel counting, here are honest results, including where it goes wrong. The code is kept the way it was written.

## How they work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/text-4ways-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/gallery/text-4ways-dark.webp"><img src="docs/images/gallery/text-4ways-light.webp" alt="TextDetection4Ways step by step: the input digits, the strokes, the text line and the boxes around each digit" width="100%"></picture></a>
      <br><b>Reading digits</b><br>No OCR library, just how the ink is spread over four quadrants
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/text-profile-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/gallery/text-profile-dark.webp"><img src="docs/images/gallery/text-profile-light.webp" alt="TextDetectionUsingProfile: the receipt with the 14 rows the program found, next to its gray window" width="100%"></picture></a>
      <br><b>Finding lines on a receipt</b><br>Count the ink per row, cut where it drops
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/breathing-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/gallery/breathing-dark.webp"><img src="docs/images/gallery/breathing-light.webp" alt="Counting breaths, schematic: find skin, find the base of the neck, trace the collar and turn its movement into breaths" width="100%"></picture></a>
      <br><b>Counting breaths</b><br>Watch where the neck meets the collar (schematic)
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/heartbeat-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/gallery/heartbeat-dark.webp"><img src="docs/images/gallery/heartbeat-light.webp" alt="Heart rate from skin colour, schematic: average the red of the skin pixels in every frame and count its rises and falls" width="100%"></picture></a>
      <br><b>Estimating a heart rate</b><br>Follow the redness of the skin (schematic)
    </td>
  </tr>
</table>

## The programs

| Program | Input | Result |
|---|---|---|
| [TextDetection4Ways](docs/programs.md#textdetection4ways-digits-by-quadrants) | `TEST.jpg` | 8 of the 11 digits right |
| [TextDetectionUsingProfile](docs/programs.md#textdetectionusingprofile-lines-by-projection) | `7.jpg` | Finds all 14 lines of the receipt; the blocks don't work out |
| [TextDetection](docs/programs.md#textdetection-webcam-ocr) | webcam | Letters and digits, with a CNN classifier; mixes up 0 and O |
| [NecklineDetection](docs/programs.md#counting-breaths) (two versions) | webcam | Counts breaths; not tried here, for lack of a webcam |
| [heartbeats, FaceAndHeartbeatDetection](docs/programs.md#estimating-a-heart-rate) | webcam | Beats per minute on the frame; not tried here either |

These are homework experiments, not something to measure your health with.

## Quick start

The programs need OpenCV 3, which the Dockerfile brings along:

```sh
git clone https://github.com/NatLee/ntou-cs-opencv-hw.git
cd ntou-cs-opencv-hw
docker build -t ntou-cs-opencv-hw .     # builds all seven into /src/build in the image
```

To build them natively, or to see what each program needs to run, read [building and running](docs/building.md).

## Documentation

| Document | What's in it |
|---|---|
| [The programs](docs/programs.md) | How each one works, real output, the odd bits and why they happen, history |
| [Building and running](docs/building.md) | Docker and CMake, inputs and model files, folder layout |

## License

[MIT](LICENSE)
