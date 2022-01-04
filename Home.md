# ForegroundObjectTracker

---

# Home

## Introduction
This tool can be used to detect, track and predict the position, size, speed and acceleration of foreground objects in a video.
Featuring a novel background subtraction method using **Dominant Sparse Optical Flow**.

It is compatible with python3 and requires the following libraries:
- numpy
- opencv2 (opencv-python)

You can install the library and it's dependencies with pip by downloading the wheel from this repository's release section
(e.g. ForegroundObjectTracker-X.X.X-py3-none-any.whl) and running the following command in a shell:
```shell
pip install -U ForegroundObjectTracker-X.X.X-py3-none-any.whl
```

### [Examples](./Snippets.md)

## Inner workings

This tracker uses Optical Flow, Kalman Filters and several other image treatment algorithms. But unlike most
implementations, the use of Optical Flow is very uncommon.

Usually, we would use any type of Background Subtraction algorithm allows to isolate the foreground pixels, then
use Dense Optical Flow to get every foreground pixels' displacement, and finally cluster those who are close to each
other and have the same flow direction and magnitude.

However, this project is destined for cases of moving camera scenarios, and Background Subtraction algorithms either
need a static background reference or are extremely ineffective when the whole background is moving. This is why this
project features a very uncommon use of Optical Flow, instead of using it to compute the foreground movement, it uses
it for the camera movement.

By selecting a set of points evenly distributed throughout the image and analyzing them with a Sparse Optical Flow 
algorithm, we get an approximation of the **homography matrix** representing the camera movement. This treatment will,
from there on, be referred to as **Dominant Sparse Optical Flow.** From this homography matrix, we can project the
previous frame onto the new frame's space and subtract them. Thus, the resulting image will be an approximation of 
the foreground's moving pixels.

From there, we can use classical image analysis algorithms to remove any noise and cluster those pixels into detections.
Finally, each detection is associated with a **Kalman Filter**, smoothing out any remaining noise and providing accurate
trajectory prediction.

#### 

## Tracker Classes

Three tracker classes are made available in this package. The proposed solution is shipped in the **DSOF** class, or
it's alias **ForegroundObjectTracker**.

SOF and DOF are classical classes of Optical Flow for reference and benchmarking.
Each class has its strengths so feel free to try them out.

|       Class name        |    Optical Flow Algorithm    |                Strengths                 | Performance |                                Notes                                 |
|:-----------------------:|:----------------------------:|:----------------------------------------:|:-----------:|:--------------------------------------------------------------------:|
| ForegroundObjectTracker |              -               |                    -                     |      -      |                            Alias for DSOF                            |
|          DSOF           | Dominant Sparse Optical Flow | Most effective for moving camera footage |   Fastest   |  Proposed enhancements, should perform better for any moving camera  |
|           SOF           |     Sparse Optical Flow      |      Base for moving camera footage      |    Fast     |                                  -                                   |
|           DOF           |      Dense Optical Flow      | Most sensitive for static camera footage |   Slowest   |                                  -                                   |

N.B.: Any of the trackers can be used and replaced without changes to your workflow. 

#### Parameters

|   Parameter   |          Possible values (**_DEFAULT_**)           |                              Notes                               |
|:-------------:|:--------------------------------------------------:|:----------------------------------------------------------------:|
|    display    | DISPLAY_NONE, **_DISPLAY_OVERLAY_**, DISPLAY_DEBUG | Whether to open a display window,<br/>or just return the results |
| write_footage |                 **_False_**, True                  |        Write the footage with its detections on the disk         |
