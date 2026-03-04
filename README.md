# Skin Lesion Segmentation Comparison

This project compares two segmentation approaches for skin lesion masks on the ISIC 2016 subset:

- Classical unsupervised segmentation with K-Means clustering on RGB pixels
- Supervised deep learning segmentation with a U-Net model

## Notebook Scope

The notebook is a full end-to-end experiment that:

1. Loads the ISIC 2016 training and test images plus ground-truth masks
2. Verifies image/mask filename alignment
3. Resizes images and masks to `128 x 128`
4. Runs a K-Means segmentation baseline
5. Evaluates the baseline with overlap and pixel metrics
6. Builds and trains a U-Net segmentation network
7. Compares both methods quantitatively and visually

## Dataset Setup

The notebook is written for a Colab-style layout and expects:

```text
/content/dataset/
  ISBI2016_ISIC_Part1_Training_Data/
  ISBI2016_ISIC_Part1_Training_GroundTruth/
  ISBI2016_ISIC_Part1_Test_Data/
  ISBI2016_ISIC_Part1_Test_GroundTruth/
```

Observed counts in the notebook:

- Training images: `900`
- Training masks: `900`
- Test images: `379`
- Test masks: `379`

After preprocessing:

- Training tensor shape: `(900, 128, 128, 3)`
- Training mask shape: `(900, 128, 128, 1)`

## Methods

### 1. K-Means Baseline

The classical method treats each pixel as an RGB feature vector and clusters pixels with OpenCV K-Means. The segmented image is converted to grayscale, then thresholded into a binary lesion mask.

Tested cluster counts:

- `K = 2`
- `K = 3`
- `K = 4`

The notebook evaluates the baseline on the first `100` training samples using:

- Dice
- IoU
- Precision
- Recall
- Pixel Accuracy

### 2. U-Net Model

The deep learning method uses a compact U-Net-style encoder-decoder network with skip connections.

From the notebook/presentation:

- Input size: `128 x 128 x 3`
- Train/validation split: `720 / 180` (`80/20`)
- Optimizer: `Adam`
- Loss: `binary_crossentropy`
- Epochs: `50`
- Batch size: `8`
- Reported trainable parameters: `471,553`

Tracked metrics during training:

- Dice
- IoU
- Precision
- Recall
- Pixel Accuracy

## Results

### K-Means (mean metrics)

| Method | Dice | IoU | Precision | Recall | Pixel Acc |
| --- | ---: | ---: | ---: | ---: | ---: |
| K-Means (`K=2`) | 0.77 | 0.67 | 0.83 | 0.75 | 0.89 |
| K-Means (`K=3`) | 0.77 | 0.67 | 0.73 | 0.89 | 0.86 |
| K-Means (`K=4`) | 0.75 | 0.66 | 0.74 | 0.85 | 0.86 |

Interpretation from the presentation:

- `K=2` and `K=3` are the best K-Means settings overall
- `K=2` gives the strongest precision and pixel accuracy
- `K=3` improves recall but introduces more false positives
- `K=4` tends to over-segment and slightly reduces quality

### U-Net (reported final performance)

Final validation metrics reported in the presentation:

- Validation loss: `0.178`
- Validation Dice: `0.8681`
- Validation IoU: `0.7728`
- Validation Precision: `0.8892`
- Validation Recall: `0.8573`
- Validation Pixel Accuracy: `0.9325`

Final training metrics reported:

- Training loss: `0.1608`
- Training Dice: `0.8787`
- Training IoU: `0.7878`
- Training Precision: `0.9049`
- Training Recall: `0.8639`
- Training Pixel Accuracy: `0.9356`

The presentation notes that training and validation metrics are close, suggesting limited overfitting.

### Direct Comparison

| Method | Dice | IoU | Precision | Recall | Pixel Acc |
| --- | ---: | ---: | ---: | ---: | ---: |
| K-Means (`K=2`) | 0.77 | 0.67 | 0.83 | 0.75 | 0.89 |
| U-Net | 0.86 | 0.78 | 0.87 | 0.89 | 0.93 |

Key takeaway:

- U-Net outperforms the classical baseline across every reported metric
- The largest gains are in overlap quality (`Dice`, `IoU`) and lesion coverage (`Recall`)
- K-Means remains a useful lightweight baseline, but it is more sensitive to lighting, color variation, thresholding, and the choice of `K`

## Practical Difference Between the Two Approaches

### K-Means

- Unsupervised: does not learn from labeled masks
- Fast and simple to run
- Depends heavily on color separation between lesion and background
- Struggles when illumination changes or foreground/background colors overlap
- Produces less stable boundaries

### U-Net

- Supervised: learns from image/mask pairs
- Uses spatial context and learned features, not only pixel color
- Produces smoother and more accurate boundaries
- More robust to variation in lesion appearance
- Requires training time and GPU support for best performance


## Notes

- The results in this README are taken from the provided presentation and aligned with the notebook structure.
- If you rerun training, exact U-Net metrics may differ because of randomness, environment differences, or data split changes.
