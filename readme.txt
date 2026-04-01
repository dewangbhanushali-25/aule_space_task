# Satellite Port Computer Vision Challenge

## Overview

This project solves a computer vision challenge involving detection, orientation estimation, navigation, and perspective transformation of a satellite docking port.

---

## Tasks Implemented

### Task (a): Rotation Estimation

* Detected the outer square using contours
* Detected the circular marker using Hough Transform
* Computed rotation angle using vector geometry

---

### Task (b): Camera Navigation

* Simulated camera movement using a sliding crop window
* Implemented a spiral search strategy
* Detected the circular marker to stop navigation

---

### Task (c): Perspective Transformation

* Applied homography to simulate a right-side (22.5°) camera view
* Used point mapping between source and destination corners

---

### Task (d): View Transition

* Simulated camera motion from angled view to front view
* Generated intermediate frames using gradual perspective changes

---

## Requirements

Install dependencies using:

```
pip install -r requirements.txt
```

Main libraries used:

* OpenCV
* NumPy
* Matplotlib

---

## How to Run

1. Place the input image (`image.png`) in the project folder
2. Run the notebook 
3  also has gif

---

## Notes

* The solution assumes a planar surface, allowing use of homography


---

