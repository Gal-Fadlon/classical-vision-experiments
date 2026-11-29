# Measuring structure in images with classical vision

## The problem

These notebooks solve three kinds of inverse problem. Known points on a flat target reveal how a camera projects the world. Repeated evidence along a ring reveals a circle. Agreement between local image gradients reveals a region. Each notebook returns its estimate to image coordinates so the result can be checked against the pixels that produced it.

The measurements have different units and different sources of ambiguity. A checkerboard corner is a point in pixels corresponding to a known point on a plane. A coin edge is a set of local intensity changes that could belong to several candidate circles. A grayscale pixel in a shaded object may look more like the background than its immediate neighbors. Choosing an appropriate intermediate representation is part of each solution.

Across the notebooks, the recurring design decision is what evidence can reasonably be combined. Calibration pools corresponding corners across views of one target. Circle detection pools support from different pixels that agree on a center and radius. Relaxation labeling pools nearby confidence values that agree on a region label. The frequency-domain example uses the regularity of repeating artifacts, which concentrate much of its energy at a few spatial frequencies.

## Architecture of the three vision pipelines

![Three measurement paths showing projected checkerboard corners, circle-center votes and iterative neighborhood support](assets/architecture.svg)

## Camera calibration and periodic interference

Twenty photographs of a checkerboard provide multiple views of the same 7 × 7 array of inner corners. Fit shared camera intrinsics and lens distortion, then project known points back through the estimated camera. Comparing pinhole and distortion-aware projections asks whether modeling the lens moves predicted corners toward their measured locations. The fitted horizontal and vertical focal lengths are approximately **1,287 and 1,277 pixels**.

The same notebook examines an image obscured by vertical bars. Their regular spacing produces a pair of peaks on the horizontal frequency axis. The implementation zeros the two coefficients 20 bins either side of the centered spectrum, then inverts the transform. The restored image below shows what those two coefficients accounted for. The filter coordinates are specific to this image. [Calibration and Fourier notebook](notebooks/camera-calibration-and-fourier-filtering.ipynb)

![Cat behind bars, centered spectrum, filtered spectrum and recovered image](assets/camera-calibration-and-fourier-filtering.png)

### What is shared across the camera views?

The checkerboard defines a flat coordinate system. Every detected corner has a known location relative to its neighbors even when the camera moves. The calibration estimates one shared camera matrix and one set of distortion coefficients, together with a separate pose for each successful view. A change in pose can explain why a target moves across the frame. The shared parameters have to explain the pattern of projections across all those poses.

For a selected view, rotate and translate the world points into camera coordinates, project them into pixels, and compare the result to the measured corners. The matrix from the recorded fit places the principal point near (586, 775) pixels. A focal length measured in pixels belongs with the image size used for calibration. Resizing a photograph without scaling its camera matrix changes where the predicted points land. This is why the overlay can reveal a coordinate error even when a set of fitted numbers looks plausible.

The periodic-bar example has a different diagnostic. Real-valued images give conjugate pairs in the Fourier spectrum. The mask removes both members of the chosen pair, preserving the symmetry of the filtered signal. It leaves the central component in place, retaining the overall brightness. Fine details with energy at the two discarded frequencies are also affected, which limits how literally to interpret the recovered texture.

## Edges and circle voting

Start with the sign changes of a smoothed second derivative. Compare the detected edges with Canny on a noisy coin image, then use an edge map to recover complete circles. For each integer radius from 2 to 30 pixels, convolve the map with a ring kernel. A high response means many edge pixels lie around the candidate center at that radius.

Rank candidates and suppress nearby centers before drawing the survivors. The implementation **requests ten circles**, so the ten outlines below show which candidates survived the ranking. Their placement on the rims is the visual check. [Edge and circle notebook](notebooks/edge-and-circle-detection.ipynb)

![Detected circles overlaid on the coin scene](assets/edge-and-circle-detection.png)

### From a local edge to a global circle

The center of a circle typically lies away from its visible rim. A local edge detector consequently cannot identify the center by looking only at the intensity there. At a fixed radius the ring kernel tests whether many edge pixels lie at the right displacement around a candidate center. Stacking those two-dimensional response maps over the 29 radii produces the three-dimensional search space. A candidate is a tuple of center coordinates, radius and vote score.

Neighboring centers or radii can receive high scores for the same coin. After ranking the hypotheses, the implementation suppresses a candidate center too close to one already selected, using a distance threshold proportional to its radius. This helps avoid spending the ten available slots on small shifts of the strongest outline. Raw ring support also depends on how much of a circumference appears in the edge map. A partial rim and a complete rim of the same coin need not rank equally.

## Segmentation by relaxation labeling

A grayscale region can change brightness across its surface, so a single intensity threshold may cut it in two. Estimate local gradients, group recurring gradient vectors into candidate labels and give each pixel a confidence for each label. On each iteration a neighborhood kernel gathers support for the labels, then confidence is updated until the change in the aggregate measure falls below 10⁻⁷. The final image assigns the highest-confidence label at each pixel.

The oval and triangle separate from their backgrounds. The overlapping blobs retain an internal boundary, a useful place to inspect the effect of neighborhood agreement. [Relaxation-labeling notebook](notebooks/relaxation-labeling.ipynb)

![Segmentations of overlapping blobs, an oval and a triangle](assets/relaxation-labeling.png)

## Results and interpretation

The initial label set is estimated from recurring gradients in the image. Each candidate label receives its own confidence layer, which can be read as a two-dimensional map of support for that label. The compatibility kernel is a 5 × 5 neighborhood with weights of 1/25. Convolution gathers local agreement in each layer before the confidence refresh and final label choice. The stopping threshold controls the change of an aggregate measure across iterations. It does not impose a particular number of output regions.

The three published outputs are visual tests on the bundled inputs. Calibration yields numerical intrinsics and a point overlay. Circle detection yields object parameters that can be drawn back over the rims. Segmentation yields a categorical pixel array displayed with distinct brightness levels. Comparing label numbers directly across two different images would have little meaning because each image generates its own candidate set. The boundaries within each displayed scene are the quantities to inspect.

## Getting started

Use Python 3.11 and run the following from the repository root. Open any notebook and run all cells in order. Inputs are included in the data directory.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab notebooks
```
