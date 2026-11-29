# Classical vision experiments

Three executable notebooks recover structure from image measurements. Each pairs its algorithm with a visual check on the same input, from projecting a calibration target back into a photograph to drawing the circles that won a Hough vote.

![Coin outlines recovered from a grayscale image](assets/edge-and-circle-detection.png)

| Experiment | Method | Observed result |
| --- | --- | --- |
| [Camera geometry and frequency filtering](notebooks/camera-calibration-and-fourier-filtering.ipynb) | Fit intrinsics and lens distortion to a 7 × 7 corner grid in 20 views. Compare pinhole projection with distortion-aware projection. | The original fit estimated focal lengths of about 1,286 and 1,277 pixels along the two image axes. |
| [Edges and circles](notebooks/edge-and-circle-detection.ipynb) | Compare zero crossings under noise, detect edges, then vote over candidate circle centers and radii. | Ten outlines appear in the pictured coin scene. This is a single-image detection count. |
| [Relaxation labeling](notebooks/relaxation-labeling.ipynb) | Initialize labels from recurring gradient vectors and iteratively update pixel confidence using neighborhood support. | The oval and triangle separate from their backgrounds. The overlapping blobs retain an interior boundary. |

## Removing periodic interference

The bars on the input image repeat at nearly fixed spacing. The notebook locates their energy in the Fourier magnitude spectrum, suppresses the selected frequencies, and transforms back to image space.

![Input, frequency spectrum, filter and recovered cat image](assets/camera-calibration-and-fourier-filtering.png)

## Segmenting by local agreement

![Segmentation of overlapping blobs, an oval and a triangle](assets/relaxation-labeling.png)

## Getting started

Use Python 3.11 and run the following from the repository root. Open any notebook and run all cells in order. Inputs are included in the data directory.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab notebooks
```
