# Object Tracking with OpenCV

Detect and track moving objects in a video without training a model. The background is estimated from the video itself, every frame is compared against it, and whatever is different is marked with a bounding box.

The input is `vtest.avi`, the standard OpenCV sample video: a fixed camera looking at a walkway.

![Detections](images/step8_detections.jpg)

## Pipeline

### 1. Background model

30 frames are picked at random and their median is taken pixel by pixel. A pixel that is a person in only a few of the 30 frames ends up in the background; a pixel that is wall or road in almost all of them stays. The mean of the same frames is computed too, but a person caught in one of them leaves a pale ghost in the mean, so the median is the one used.

![Median background](images/step1_median_background.jpg)

### 2. The frame to test

Both images are converted to grayscale, so each pixel is one number and can be compared directly.

![Input frame](images/step4_input_frame.jpg)

### 3. Difference with the background

`cv2.absdiff(gray_frame, gray_frame_median)` gives 0 where a pixel looks like the background and a high value where something is in front of it. Only the people stay bright.

![Foreground](images/step5_foreground.jpg)

### 4. Blur

`cv2.GaussianBlur` with an 11x11 kernel averages each pixel with its neighbours, so single noisy pixels do not become objects.

### 5. Threshold

Otsu picks the cut-off value automatically, keeping the one that separates the two groups of pixels best, so no threshold has to be chosen by hand. The result is a binary image: white objects, black background.

![Binary mask](images/step7_threshold.png)

### 6. Contours and bounding boxes

`cv2.findContours` with `RETR_EXTERNAL` and `CHAIN_APPROX_SIMPLE` gives the outer outline of every white area. `cv2.boundingRect` turns each outline into a rectangle and `cv2.rectangle` draws it on the original frame.

## Files

| File | What it is |
| --- | --- |
| `object_tracking.ipynb` | the pipeline cell by cell, with the output of every step |
| `images/` | the output of each step as an image |
| `requirements.txt` | opencv-python, numpy, matplotlib |

## The sample video

The notebook reads `vtest.avi` from the same folder. It is the sample video that ships with OpenCV:

```
curl -O https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/vtest.avi
```

Any other video from a fixed camera works the same way, with the same file name in the first cell.

## How to run

```
pip install -r requirements.txt
jupyter notebook object_tracking.ipynb
```

Run the cells in order. It also opens in Colab or VS Code.

## Limitations

- The camera has to stay still. If it moves, the whole background changes and everything is detected as an object.
- Someone who stands still for a long time slowly becomes part of the background.
- Shadows are detected as objects, because they also differ from the background.
- There are no identities: each frame is handled on its own, so the same person gets a new box every frame and boxes are not linked across frames.
