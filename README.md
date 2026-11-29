# Measuring structure in images with classical vision

These notebooks solve three kinds of inverse problem. Known points on a flat target reveal how a camera projects the world. Repeated evidence along a ring reveals a circle. Agreement between local image gradients reveals a region. Each notebook returns its estimate to image coordinates so the result can be checked against the pixels that produced it.

![Three measurement paths showing projected checkerboard corners, circle-center votes and iterative neighborhood support](assets/architecture.svg)

## Camera calibration and periodic interference

Twenty photographs of a checkerboard provide multiple views of the same 7 × 7 array of inner corners. Fit shared camera intrinsics and lens distortion, then project known points back through the estimated camera. Comparing pinhole and distortion-aware projections asks whether modeling the lens moves predicted corners toward their measured locations. The fitted horizontal and vertical focal lengths are approximately **1,287 and 1,277 pixels**.

The same notebook examines an image obscured by vertical bars. Their regular spacing produces a pair of peaks on the horizontal frequency axis. The implementation zeros the two coefficients 20 bins either side of the centered spectrum, then inverts the transform. The restored image below shows what those two coefficients accounted for. The filter coordinates are specific to this image. [Calibration and Fourier notebook](notebooks/camera-calibration-and-fourier-filtering.ipynb)

![Cat behind bars, centered spectrum, filtered spectrum and recovered image](assets/camera-calibration-and-fourier-filtering.png)

## Edges and circle voting

Start with the sign changes of a smoothed second derivative. Compare the detected edges with Canny on a noisy coin image, then use an edge map to recover complete circles. For each integer radius from 2 to 30 pixels, convolve the map with a ring kernel. A high response means many edge pixels lie around the candidate center at that radius.

Rank candidates and suppress nearby centers before drawing the survivors. The implementation **requests ten circles**, so the ten outlines below show which candidates survived the ranking. Their placement on the rims is the visual check. [Edge and circle notebook](notebooks/edge-and-circle-detection.ipynb)

![Detected circles overlaid on the coin scene](assets/edge-and-circle-detection.png)

## Segmentation by relaxation labeling

A grayscale region can change brightness across its surface, so a single intensity threshold may cut it in two. Estimate local gradients, group recurring gradient vectors into candidate labels and give each pixel a confidence for each label. On each iteration a neighborhood kernel gathers support for the labels, then confidence is updated until the change in the aggregate measure falls below 10⁻⁷. The final image assigns the highest-confidence label at each pixel.

The oval and triangle separate from their backgrounds. The overlapping blobs retain an internal boundary, a useful place to inspect the effect of neighborhood agreement. [Relaxation-labeling notebook](notebooks/relaxation-labeling.ipynb)

![Segmentations of overlapping blobs, an oval and a triangle](assets/relaxation-labeling.png)

## Getting started

Use Python 3.11 and run the following from the repository root. Open any notebook and run all cells in order. Inputs are included in the data directory.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab notebooks
```
