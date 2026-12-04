# Pattern Recognition - Image Processing & Classification in MATLAB

MATLAB scripts from a pattern recognition / digital image processing course.
They cover the full classical pipeline: noise modelling, spatial and frequency
domain filtering, statistical feature extraction, classical classifiers,
image registration, wavelet-based image fusion and noise-variance estimation.

Every file is plain MATLAB (.m). There is no build step: open the file you want
in MATLAB and press Run.

## Scripts

| File | What it does |
| --- | --- |
| `Data acquisition and feature extrcation.m` | Extracts 7 statistical features per image (mean, variance, standard deviation, median, mode, skewness, kurtosis), splits the set, then trains KNN, SVM and Naive Bayes and prints accuracy, sensitivity and specificity for each. |
| `Classifiers.m` | The same classification task in a compact form with 5 features (standard deviation, mean, variance, median, mode) and SVM, KNN (k = 3) and Naive Bayes. |
| `Statstical Features of an Image.m` | Computes mean, variance, standard deviation, median and mode for an image and for four processed versions of it (Gaussian noise, histogram equalisation, adaptive equalisation, median filtered) and assembles the result into a 5x5 feature matrix. |
| `Adaptivefilter.m` | Adaptive median filter. The window starts at 3x3 and grows up to `MaxSizeFilter` while the local median is still an impulse. Call it as `AdaptiveFilter(noisyImage, 7)`. |
| `Periodic_Noise.m` | Adds salt-and-pepper, speckle and periodic noise to one image, removes them with a median filter, removes the periodic pattern with a ring (band-reject) filter in the frequency domain, and reports the MSE of each restoration. |
| `notchfilter.m` | Band-reject filter in the frequency domain, built with `poly2mask`, that zeroes the ring of frequencies holding a periodic pattern and reconstructs the image with the inverse FFT. |
| `Wavelet Transform.m` | Image fusion: db2 wavelet decomposition of two images, average rule on the approximation coefficients, max rule on the details, inverse transform, then correlation and SNR of the fused image against each source. |
| `Transformed.m` | Image registration: SURF feature detection and matching on a scaled and rotated copy of an image, similarity transform estimation, and recovery of the original with `imwarp`. Runs on MATLAB's built-in `cameraman.tif`. |
| `evar.m` | Estimates the variance of additive Gaussian noise in gridded data by minimising the generalised cross-validation score of a thin-plate smoothing spline. |

`interpolation.m` in the current tree is a binary file, not source code - it is
left over from an upload and should be removed or replaced with the real script.

## Requirements

- MATLAB R2018b or newer. The SVM calls use `fitcsvm` / `predict`; the older
  `svmtrain` / `svmclassify` were removed in R2018b.
- Toolboxes:
  - Image Processing Toolbox (`imnoise`, `medfilt2`, `rgb2gray`, `histeq`, `poly2mask`, ...)
  - Statistics and Machine Learning Toolbox (`fitcknn`, `fitcsvm`, `fitcnb`)
  - Wavelet Toolbox (`dwt2`, `idwt2`)
  - Computer Vision Toolbox (`detectSURFFeatures`, `estimateGeometricTransform`)
  - Bioinformatics Toolbox (`crossvalind`, `classperf` in the two classification scripts)

## Input images

The image files used in the course are not part of the repository. Each script
reads its input from the working directory:

| Script | Expected file |
| --- | --- |
| `Data acquisition and feature extrcation.m` | `DIR1.jpg` ... `DIR10.jpg` |
| `Classifiers.m` | `DIR1.jpg` ... `DIR10.jpg` |
| `Statstical Features of an Image.m` | `PR1.jpeg` |
| `Periodic_Noise.m` | `coin.png` |
| `notchfilter.m` | `1.jpg` |
| `Transformed.m` | `cameraman.tif` (built into MATLAB) |

Put the images next to the scripts, or change the file names at the top of each
file. The two classification scripts expect the first five images to be one
class (label 0) and the last five the other (label 1).

## Notes and limits

- The classification scripts work on 10 images, so a 40-50% hold-out leaves
  4-6 test images and a single misclassification moves the accuracy by about
  20 points. They demonstrate the pipeline; they are not benchmarks.
- Features are computed per image with no normalisation or standardisation.
- `Classifiers.m` and `Data acquisition and feature extrcation.m` compute
  slightly different feature sets (5 and 7 features); keep that in mind when
  comparing their printed numbers.
- The scripts call `save` on the training and test sets, which writes `.mat`
  files into the working directory.

## Credits

`evar.m` is third-party code by Damien Garcia (BiomeCardio.com), implementing
the method in: Garcia D., *Robust smoothing of gridded data in one and higher
dimensions with missing values*, Computational Statistics & Data Analysis,
2010;54:1167-1178. The original header is kept in the file.
