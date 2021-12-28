# ForegroundObjectTracker wiki

---
## Introduction
This tool can be used to detect, track and predict the position, size, speed and acceleration of foreground objects in a video.

It is compatible with python3 and requires the following libraries:
- numpy
- opencv2 (opencv-python)

You can install the library and it's dependencies with pip by downloading the wheel from this repository's release section
(e.g. ForegroundObjectTracker-X.X.X-py3-none-any.whl) and running the following command in a shell:
```shell
pip install -U ForegroundObjectTracker-X.X.X-py3-none-any.whl
```

---
## Tracker Classes

Three tracker classes are made available in this package. They differ by their internal implementation of the Optical Flow algorithm.
Each has its strengths so feel free to try them out.

|       Class name        |   Optical Flow Algorithm   |                Strengths                 | Performance |                                        Notes                                         |
|:-----------------------:|:--------------------------:|:----------------------------------------:|:-----------:|:------------------------------------------------------------------------------------:|
| ForegroundObjectTracker |             -              |                    -                     |      -      |                                   Alias for C_SOF                                    |
|          C_SOF          | Custom Sparse Optical Flow | Most effective for moving camera footage |   Fastest   | Enhancements over SOF for drone footage, should perform better for any moving camera |
|           SOF           |    Sparse Optical Flow     |      Base for moving camera footage      |    Fast     |                                          -                                           |
|           DOF           |     Dense Optical Flow     | Most sensitive for static camera footage |   Slowest   |                                          -                                           |

N.B.: Any of the trackers can be used and replaced without changes to your workflow. 

### Parameters

|   Parameter   |          Possible values (**_DEFAULT_**)           |                              Notes                               |
|:-------------:|:--------------------------------------------------:|:----------------------------------------------------------------:|
|    display    | DISPLAY_NONE, **_DISPLAY_OVERLAY_**, DISPLAY_DEBUG | Whether to open a display window,<br/>or just return the results |
| write_footage |                 **_False_**, True                  |        Write the footage with its detections on the disk         |

---
## Tracker snippets

Process images from a file
```python
from ForegroundObjectTracker import ForegroundObjectTracker, DISPLAY_OVERLAY

tracker = ForegroundObjectTracker(display=DISPLAY_OVERLAY)

for detections in tracker.run_from_file(footage_path='footage.mp4'):
    print(detections)
```
Or from a series of frames
```python
from ForegroundObjectTracker import ForegroundObjectTracker, DISPLAY_OVERLAY

tracker = ForegroundObjectTracker(display=DISPLAY_OVERLAY)

frames = [...]
for frame in frames:
    detections = tracker.forward(frame)
    print(detections)
tracker.cv_cleanup()
```

---
## Detection snippets

The detection class contains all the information about one detected object.

This snippet shows how you can gather and further analyse the data returned from the tracker
```python
from ForegroundObjectTracker import ForegroundObjectTracker, DISPLAY_OVERLAY

tracker = ForegroundObjectTracker(display=DISPLAY_OVERLAY)

for detections in tracker.run_from_file(footage_path='footage.mp4'):
    for detection in detections:
        # Get center position and size
        x, y = detection.get_position()
        w, h = detection.get_size()
        # Get detection rect upper left and lower right corners
        (x0, y0), (x1, y1) = detection.get_rect()

        # Predict future center position, size, speed and acceleration
        predictions = detection.predict(steps=10)
        for prediction in predictions:
            x_, y_, w_, h_, vx_, vy_, ax_, ay_ = prediction
```

You can selectively display some detections on a custom image too
```python
import cv2
from ForegroundObjectTracker import ForegroundObjectTracker, DISPLAY_NONE

tracker = ForegroundObjectTracker(display=DISPLAY_NONE)


def meets_condition(detection):
    return detection.y < 500


for detections in tracker.run_from_file(footage_path='footage.mp4'):
    img = tracker.getFrame()  # or any other image that has the same size
    for detection in detections:
        if meets_condition(detection):
            detection.draw(img, rect_color=(0, 255, 0), trajectory_color=(0, 0, 255))

    cv2.imshow('example', img)
    if cv2.waitKey(1) in [27, ord('q'), ord('Q')]:
        break
```
