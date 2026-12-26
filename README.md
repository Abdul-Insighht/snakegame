# Hand-Gesture Controlled Snake Game (OpenCV + MediaPipe + Pygame)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pygame](https://img.shields.io/badge/Pygame-OpenCV%20%2B%20MediaPipe-green)](https://www.pygame.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Classic Snake game played completely touchlessly using **MediaPipe** webcam hand-motion tracking, frame-skipping optimization, and gesture cooldown debouncing in **Pygame**.

## Key Features
- **Latency-Tuned Gesture Loop**: Processes every 2nd webcam frame with a `40 px` directional threshold and `0.18s` cooldown to prevent accidental double-turns.

## Project Structure
```
snakegame/
├── opencv_control.py   # Integrated MediaPipe hand tracker + Pygame Snake engine
└── LICENSE             # MIT License
```

## Tech Stack
Python · OpenCV · MediaPipe · Pygame · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/snakegame.git
cd snakegame
pip install opencv-python mediapipe pygame numpy
python opencv_control.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
