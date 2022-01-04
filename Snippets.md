# ForegroundObjectTracker

---

# Snippets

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
