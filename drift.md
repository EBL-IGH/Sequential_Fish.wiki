# Drift correction

Between sequential rounds of imaging the microscope's stage moves around the different fields of view, meaning that at each cycle it needs to return precisely to the same location. Unfortunately, it often comes back with a slight offset inducing a few hundreds nanometer drift (no rotations, no deformation) we call it **drift**. For spatial quantification purpose we need to correct this drift. To do so user can define a **'reference position'** cycle which is 0 by default (i.e the first), this cycle will be used as the spatial reference for correction : each other cycle will be aligned related to this one.  So far no drift in vertical (z) axis was observed.

> **Note :** For better performance choose a reference cycle where signal is neat, for example avoid selecting a cycle where focus is a bit off, signal is bleached or other artifacts.

## Method

To avoid the addition of an extra round of imaging in a different color, to target for example fluorescent beads, we align images using the **dapi signal**. We then take advantage of the drift being without rotations nor deformations to align using the [***fourier space phase correlation***](https://en.wikipedia.org/wiki/Phase_correlation).
This concept was first developped by Kuglin & Hudson (1975) and uses Fourier transforms of images. In this space the magnitude remains unchanged with translation, however the **phase** domain undergoes a transformation. The **cross-power spectrum** is used to extract this information by keeping only its angle (normalisation). From there an inverse fourier transform yields the drift.

$\text{CrossPowerSpectrum} = F_{ref} * F^*_{drift}  = |F_{ref}(k)|^2e^{+2\pi ikd/N}$ where $d$ and $N$ are vectors representing drift and image size.

Using fluorescent beads to assess correction quality, we checked that we could align images using dapi signal with a precision of one pixel (97 nm). Consequently, we test co-localization with one pixel error and subpixel fitting is not appropriate for detection.

## Implementation

In *drift.py* step, the drift is estimated for each field of view and each cycle. This script aims only at estimating it and is not correcting anything but this information is saved in the **Drift** data table. This information is used later on in [*alignement.py*](pipeline_alignement.md) step to correct **detected spot position**.

This script implements the method described above using `skimage.registration.phase_cross_correlation` implementation (Guizar-Sicairos et al. (2008)). I found this method to be quite robust to noise but also a bit demanding in computing time and to speed it up I implemented it in parallel computing. For multiple cores CPU this reduces significatively computing time at the cost of higher memory consumption, if you find the script running out of memory lower the number of concurrent workers at line 33 : 

```python
MAX_WORKERS = min(4, multiprocessing.cpu_count())
```
Generally, drift is computed using 3D images as they contain more spatial informations to correlate, however is some case where noise is dominant applying a max projection first can be more performant. This algorithm will fallback to a 2D max projection anytime the 3D projection finds no drift.  
**Last but not least** `phase_cross_correlation` yields a 0 value drift when it finds to drift to correct which can either mean there was no drift to correct or that there were not enough spatial correlation **to find any drift to correct**.

Idealy this should be added to pipeline's parameter to be set up in GUI interface.

> **Note1 :** Keep in mind that segmentation is performed on the **reference cycle** and thus doesn't need to be corrected for drift as everything else will be corrected to match this cycle.

> **Note2 :** In downstream analysis you can correct an image using `Sequential_Fish.tools.utils.shift_array`.