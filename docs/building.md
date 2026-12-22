[Back to the README](../README.md)

# Building and running

## Build

The programs were written in Visual Studio for OpenCV 3. They use OpenCV's old C API (`IplImage`,
`cvShowImage`, `cvCreateTrackbar`, …), which OpenCV 4 removed, and `TextDetection` needs the
`text` module from opencv_contrib. The easiest way to get that toolchain is the Dockerfile, which
uses Ubuntu 18.04, the last Ubuntu release that packages OpenCV 3 (3.2):

```sh
docker build -t ntou-cs-opencv-hw .     # builds all seven into /src/build in the image
```

With OpenCV 3 and its contrib modules installed yourself, CMake 3.10 or newer builds them natively:

```sh
mkdir build && cd build && cmake .. && make
```

Each folder becomes one program of the same name, e.g. `build/TextDetection4Ways`. CMake asks for
OpenCV 3, so pointing it at OpenCV 4 stops with a clear message. CI builds the Docker image on
every pull request and every push to `master`.

## Run

Start each program from its own folder, because it opens its input files by relative path:

```sh
cd TextDetection4Ways && ../build/TextDetection4Ways
```

| Program | Input | Also needs in its folder | Quit with |
| --- | --- | --- | --- |
| `TextDetection` | webcam | the OCR model files, see below | Ctrl+C |
| `TextDetection4Ways` | `TEST.jpg` | `0.txt` … `9.txt` (in the repo) | Ctrl+C |
| `TextDetectionUsingProfile` | `7.jpg` | — | any key |
| `NecklineDetectionUsingNormalMethod` | webcam | — | any key |
| `NecklineDetectionUsingOpticalFlow` | webcam | — | any key |
| `heartbeats` | webcam | — | any key |
| `FaceAndHeartbeatDetection` | webcam | two Haar cascade files, see below | Esc |

`TextDetection` uses the CNN character classifier and language model that ship with
opencv_contrib 3.2.0:

```sh
cd TextDetection
curl -LO https://raw.githubusercontent.com/opencv/opencv_contrib/3.2.0/modules/text/samples/OCRBeamSearch_CNN_model_data.xml.gz
curl -LO https://raw.githubusercontent.com/opencv/opencv_contrib/3.2.0/modules/text/samples/OCRHMM_transitions_table.xml
```

`FaceAndHeartbeatDetection` loads two of the Haar cascades that come with OpenCV. On Ubuntu they
are in the `opencv-data` package:

```sh
cp /usr/share/opencv/haarcascades/haarcascade_frontalface_alt.xml \
   /usr/share/opencv/haarcascades/haarcascade_eye_tree_eyeglasses.xml FaceAndHeartbeatDetection/
```

`.gitignore` keeps these downloaded files out of git. Without a webcam, the five camera programs
stop right away.

## Project layout

```text
.
├── TextDetection/                       webcam OCR: main.cpp, TextDetection.cpp, TEXTRecognizer.cpp
├── TextDetection4Ways/                  digits by quadrants: Source.cpp (includes thinning.cpp),
│   ├── TEST.jpg, 1.jpg                  the test image the code reads, and one more,
│   ├── 0.txt … 9.txt                    one template per digit,
│   └── HandWrite/                       and ten handwritten templates per digit (not read by the code)
├── TextDetectionUsingProfile/           lines by projection: Source.cpp and 7.jpg
├── NecklineDetectionUsingNormalMethod/  breathing: NecklineDetection.cpp
├── NecklineDetectionUsingOpticalFlow/   breathing with optical flow: NecklineOpticalFlow.cpp, find_collar.cpp
├── heartbeats/                          heart rate from the biggest skin area
├── FaceAndHeartbeatDetection/           heart rate inside a detected face
├── docs/images/                         README pictures; their HTML sources and render.sh are in src/
├── CMakeLists.txt                       one executable per folder
├── Dockerfile                           Ubuntu 18.04 + OpenCV 3.2 toolchain, used by CI
└── .github/workflows/build.yml          CI: builds the Docker image
```
