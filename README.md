# Automated PCB Defect Detection using Python & OpenCV

By Chong Zi Hin, Mechanical Engineering, Nanyang Technological University

This tool finds defects on printed circuit board (PCB) images by comparing each board against a defect-free reference board. It processes a whole dataset in one batch and writes a defect log, annotated images and accuracy metrics.

**Result:** found 99.8% of 2,953 labelled defects across 693 images, at under 0.5 s per image. This uses generous overlap-based scoring; see the caveat below.

![Example detection](example_detection.png)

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

![Baseline](run1_baseline.png)

### Tuning (one change per run, full dataset each time)

| Run | Change | Why | Recall | Precision | Time / image |
|---|---|---|---|---|---|
| 1 | Baseline: grayscale, threshold 40, min area 40 | Standard starting point | 24.6% | 24.2% | 0.21 s |
| 2 | Threshold 40 → 20 | Copper defects are low-contrast | 98.4% | 57.2% | 0.23 s |
| 3 | Min area 40 → 100 | Many false boxes were tiny noise blobs | 98.2% | 66.0% | 0.21 s |
| 4 | Grayscale → colour | Defects under green solder mask change colour more than brightness | **99.8%** | **70.7%** | 0.45 s |

![Tuning runs](tuning_runs.png)

### Trade-off: grayscale (Run 3) vs colour (Run 4)

| | Run 3: grayscale | Run 4: colour |
|---|---|---|
| Recall | 98.2% (53 missed) | 99.8% (5 missed) |
| Precision | 66.0% | 70.7% |
| Time per image | 0.21 s | 0.45 s |

Colour differencing misses 48 fewer defects and draws fewer false boxes. The cost is roughly double the processing time. I chose colour because in failure analysis a missed defect costs far more than the extra compute time. For high-speed inline inspection, grayscale would also be a reasonable choice.

![Final results by defect type](final_by_type.png)

## Relevance to failure analysis

Checking a sample against a known-good reference is the same idea as comparing failed units with good ones in FA imaging (for example CSAM or infrared). Automating that comparison cuts the time spent inspecting by eye.

## How the results were scored (caveat)

The 99.8% figure uses generous scoring, so the true accuracy is likely lower:

- **Overlap-based matching:** a labelled defect counts as found if any detected box touches it (with 10 px tolerance). One large box covering several defects gets credit for all of them, and two boxes on the same defect both count as correct.
- **Tuned and tested on the same images:** settings were chosen by checking results on all 693 images, and the same images were used to report the result. There was no separate set of unseen boards.
- **Timing:** the same final settings measured 0.45 s and 0.32 s per image in two runs, as Colab speed varies.

## Improvements and next steps

1. **Fair scoring:** count each defect only once, and only when a box sits mostly on it (one-to-one matching at a stated IoU threshold).
2. **Testing on unseen boards:** choose settings using 7 board designs, then test once on the other 3.
3. **Fewer false alarms:** about 3 in 10 boxes are false alarms; adaptive thresholding could reduce these.
4. **Misaligned boards:** the method fails on rotated or shifted photos; image registration would align each photo first.
5. **Defect type classification:** a CNN classifier on the detected regions. This comes last, since a better model only helps once the scoring is reliable.

## How to run

1. Open `PCB_Defect_Detection.ipynb` in Google Colab.
2. Run cell 1 to download the dataset from Kaggle (about 2 min), then cell 2 to run detection on all 693 images (about 4 min).
3. To try other settings, change `THRESHOLD` and `MIN_AREA` at the top of cell 2.

**Tools:** Python, OpenCV, NumPy, pandas, Matplotlib, Google Colab
