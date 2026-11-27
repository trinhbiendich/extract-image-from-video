# Extract Image from Video

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Video%20Processing-green.svg?logo=opencv&logoColor=white)](https://opencv.org/)

A lightweight Python CLI tool for extracting sharp, non-duplicate PNG image frames from MP4 and AVI videos using OpenCV, Laplacian blur detection, and perceptual average-hash deduplication.

## Key Features

- **Video Frame Extraction**: Reads MP4 and AVI videos frame by frame via OpenCV (`cv2.VideoCapture`) and exports selected frames as zero-padded PNG images (`00001.png`, `00002.png`, etc.).
- **Blur Filtering**: Evaluates frame sharpness using the OpenCV Laplacian focus measure on grayscale frames and skips blurry frames below a configurable threshold.
- **Duplicate Frame Removal**: Uses a 64-bit perceptual average hash (`avhash` on `8x8` grayscale thumbnails via Pillow) and Hamming distance similarity comparison to filter out consecutive near-duplicate frames.
- **Custom Start Frame**: Jump directly to any starting frame index before processing.
- **Interactive Debug Preview**: Optionally displays processed frames in real time with the computed Laplacian quality score overlaid (press `q` to quit).

## Tech Stack & Project Structure

- **Language**: Python
- **Core Libraries**: OpenCV (`cv2`), NumPy, Pillow (`PIL`)

```text
extract-image-from-video/
├── setup.py           # Main CLI script for video frame extraction, blur filtering, and deduplication
├── requirements.txt   # Python package dependencies
├── LICENSE            # MIT License
└── README.md          # Project documentation
```

## Prerequisites

- Python 3.11+

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/trinhbiendich/extract-image-from-video.git
   cd extract-image-from-video
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

```bash
python setup.py -p <VIDEO_PATH> -s <SAVE_DIR> [OPTIONS]
```

### Examples

Extract sharp frames from an MP4 video starting at frame `11999` with a blur threshold of `50`:

```bash
python setup.py -p a.mp4 -f 11999 -t 50 -s C:\imgs\ -e True
```

Extract frames on Linux/macOS with duplicate removal (skip frames at least `95%` similar) and live preview enabled:

```bash
python setup.py -p input.mp4 -s ./output/ -e True -rd True -max 95 -d True
```

> **Notes:**
> - Make sure the output directory exists and include a trailing path separator (`/` or `\`) in `-s`/`--savepath` since filenames are appended directly to it.
> - Currently tested with **MP4** and **AVI** video formats.

### CLI Options

| Flag | Long Flag | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `-p` | `--path` | Yes | — | Path to the input video file |
| `-s` | `--savepath` | Yes | — | Output directory path for saved PNG images (include trailing slash) |
| `-f` | `--frame` | No | `0` | Starting frame index to begin extraction |
| `-e` | `--extract` | No | `False` | Enable saving extracted frames to disk (e.g., `-e True`) |
| `-d` | `--debug` | No | `False` | Display frames with overlaid quality score in an OpenCV window (press `q` to stop) |
| `-t` | `--threshold` | No | `60.0` | Minimum Laplacian focus score; frames below this value are skipped as blurry |
| `-rd` | `--removeduplicate` | No | `False` | Enable perceptual-hash duplicate frame removal (e.g., `-rd True`) |
| `-max` | `--percentsame` | No | `95` | Maximum allowed similarity percentage (`0–100`) between consecutive frames when deduplicating |

## Legacy Version

The original legacy version of this project is archived under the [`v0.1.0-legacy`](https://github.com/trinhbiendich/extract-image-from-video/releases/tag/v0.1.0-legacy) GitHub Release.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
