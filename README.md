# Coin Detector

Finds the coins in a photo and adds up their value. A small computer vision exercise in Python and OpenCV.

![The test photo: British coins on a grey table](capstone_coins.png)

## How it works

1. The photo is read in greyscale and blurred, so scratches and reflections matter less.
2. `cv.HoughCircles` finds the circles.
3. For each circle the script takes the radius and the average brightness of its centre.
4. Those two numbers decide between 1p, 2p, 5p, 10p and 50p, and the total is written on the picture.

## Run it

```sh
pip install opencv-python numpy
python capstone_project.py
```

## Limits

The thresholds were set by hand for this one photo. Another camera, distance or light needs new ones. To make it general I would measure every coin against a reference coin in the same picture.
