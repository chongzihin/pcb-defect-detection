# Automated PCB Defect Detection using Python & OpenCV

By Chong Zi Hin, Mechanical Engineering, Nanyang Technological University

This tool finds defects on printed circuit board (PCB) images by comparing each board against a defect-free reference board. It processes a whole dataset in one batch and writes a defect log, annotated images and accuracy metrics.

**Result:** found 99.8% of 2,953 labelled defects across 693 images, at under 0.5 s per image.

![Example detection](results/example_detection.png)

## Method

1. **Match** each test image to its defect-free reference board.
2. **Blur** both images with a 5x5 Gaussian filter to suppress camera and JPEG noise.
3. **Subtract** the images per colour channel and keep the largest difference at each pixel.
4. **Threshold** differences above 20 (out of 255), then apply **morphology** (opening + dilation) to remove specks and merge fragments.
5. **Find contours** to locate each defect, ignoring blobs under 100 px.
6. **Validate** the detections against the labelled annotations, then repeat for every image.

**Scoring:** a detection counts as correct if its box overlaps a labelled defect box, with 10 px tolerance. This rule is lenient; IoU-based scoring would give lower numbers.

## Results

**Dataset:** [PCB Defects (Kaggle, akhatova)](https://www.kaggle.com/datasets/akhatova/pcb-defects), 693 images, 6 defect types.

### Baseline

I started with grayscale differencing, the standard first approach. It assumes a defect shows up as a change in brightness. Missing holes (bright silver on dark green) were all detected. Copper defects under the green solder mask were mostly missed, because their brightness change fell below the threshold.

![Baseline](results/run1_baseline.png)

### Tuning (one change per run, full dataset each time)

| Run | Change | Why | Recall | Precision | Time / image |
|---|---|---|---|---|---|
| 1 | Baseline: grayscale, threshold 40, min area 40 | Standard starting point | 24.6% | 24.2% | 0.21 s |
| 2 | Threshold 40 → 20 | Copper defects are low-contrast | 98.4% | 57.2% | 0.23 s |
| 3 | Min area 40 → 100 | Many false boxes were tiny noise blobs | 98.2% | 66.0% | 0.21 s |
| 4 | Grayscale → colour | Defects under green solder mask change colour more than brightness | **99.8%** | **70.7%** | 0.45 s |

![Tuning runs](results/tuning_runs.png)

### Trade-off: grayscale (Run 3) vs colour (Run 4)

| | Run 3: grayscale | Run 4: colour |
|---|---|---|
| Recall | 98.2% (53 missed) | 99.8% (5 missed) |
| Precision | 66.0% | 70.7% |
| Time per image | 0.21 s | 0.45 s |

Colour differencing misses 48 fewer defects and draws fewer false boxes. The cost is roughly double the processing time. I chose colour because in failure analysis a missed defect costs far more than the extra compute time. For high-speed inline inspection, grayscale would also be a reasonable choice.

![Final results by defect type](results/final_by_type.png)

## Relevance to failure analysis

Checking a sample against a known-good reference is the same idea as comparing failed units with good ones in FA imaging (for example CSAM or infrared). Automating that comparison cuts the time spent inspecting by eye.

## Limitations and next steps

- It needs an aligned reference image, so rotated boards fail. Next step: image registration.
- It finds defects but does not say what type they are. Next step: a CNN classifier on the detected regions.
- At 70.7% precision, some false alarms remain. Next step: adaptive thresholding.

## How to run

1. Open `PCB_Defect_Detection.ipynb` in Google Colab.
2. Run all cells. The first cell downloads the dataset from Kaggle (about 1 min); a full run takes about 5 min.
3. To compare methods, change the settings cell (`USE_COLOUR`, `THRESHOLD`, `MIN_AREA`).

**Tools:** Python, OpenCV, NumPy, pandas, Matplotlib, Google Colab
