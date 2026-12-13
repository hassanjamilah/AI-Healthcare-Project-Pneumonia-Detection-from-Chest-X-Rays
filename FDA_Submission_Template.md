# FDA Submission

**Your Name:** Hassan Jamila

**Name of your Device:** Chest X-Ray Pneumonia Classifier

## Algorithm Description

### 1. General Information

**Intended Use Statement**

The proposed software analyzes frontal digital chest radiographs from adults being evaluated for suspected pneumonia. It produces an image-level pneumonia score and a binary flag for radiologist review. The flag would be displayed after image acquisition, alongside the image and available clinical information. The current model is a course prototype.

**Indications for Use**

The proposed population is adults aged 18–95 undergoing AP or PA chest radiography in emergency, inpatient, or outpatient settings. The NIH data include both frontal views and span ages 1–95 after excluding implausible ages from the descriptive summary. AP accounted for 40.0% of all images and 56.0% of images labeled pneumonia. The observed 1.28% positive label rate describes the broad NIH dataset. Prevalence and performance in the proposed clinical population require separate measurement.

**Device Limitations**

The proposed use is limited to frontal chest radiographs. Performance for pediatric patients, other projections, other modalities, and patient subgroups has not been established. The model was evaluated against report-derived image labels, and the validation results do not establish diagnostic performance against a clinical reference standard. Infiltration, edema, effusion, and other findings can co-occur with pneumonia. The current evaluation does not establish how well the model distinguishes them.

**Clinical Impact of Performance**

A false positive could prompt unnecessary review or follow-up. A false negative could delay review if clinical staff relied on the flag. At the selected threshold, the model flagged every image in the internal validation set, so it offered no prioritization. These results do not support clinical use of the current checkpoint.

### 2. Algorithm Design and Function

```text
DICOM file
    ↓
Read the DICOM header with pydicom
    ↓
Check modality, body part, view position, and image type
    ├─ Unsupported or missing fields → report why the file was skipped
    ↓
Decode eligible image pixels
    ↓
Convert grayscale to RGB, resize to 224 × 224, and apply VGG16 preprocessing
    ↓
VGG16 feature extractor through block5_pool
    ↓
Flatten → dropout → dense layers with dropout → one sigmoid score
    ↓
Compare score with the selected threshold → binary flag
```

**DICOM Checking Steps**

`check_dicom()` requires a digital radiography modality of `DX` or `CR`, a body part of `CHEST`, an `AP` or `PA` view, and an `ImageType` whose first value is `ORIGINAL` or `DERIVED`. The notebook reports missing or unsupported values and skips those files before decoding pixels or scoring them.

All six supplied files lacked `ViewPosition` and `ImageType`. In addition, `test4.dcm` specifies `RIBCAGE`, and `test5.dcm` specifies `CT`. The notebook checked all six and skipped each one. This run verified the rejection path for the supplied files.

**Preprocessing Steps**

The supplied DICOM pixels are converted from grayscale to three RGB channels, resized to 224 × 224 with nearest-neighbor interpolation, and converted to a single-image batch of `float32` values. The model applies the same VGG16 `preprocess_input` used by the training and validation generators. This preprocessing uses the VGG16 channel means, so the separate mean and standard deviation arguments in the inference template are unused.

**CNN Architecture**

The model uses ImageNet-pretrained VGG16 through `block5_pool`, which produces a 7 × 7 × 512 feature map. A flatten layer and dropout feed three dense layers with 1,024, 512, and 256 ReLU units. Each of those dense layers is followed by dropout. A single sigmoid unit produces the final score.

### 3. Algorithm Training

| Parameter | Recorded configuration |
|---|---|
| Training augmentation | Random rotation up to ±5° and horizontal and vertical shifts up to ±3% of image size. Nearest fill mode. |
| Validation augmentation | None. The validation generator applies resizing and VGG16 preprocessing. |
| Batch size | 32 |
| Optimizer and loss | Adam with its default learning rate of 0.001. Binary cross-entropy. |
| Frozen and fine-tuned layers | No layers were frozen. The retained VGG16 layers and the added head were trainable. |
| Added layers | Flatten, four dropout layers at rate 0.5, three ReLU dense layers, and one sigmoid output. |
| Training and checkpoint | Five epochs. The checkpoint tracked minimum validation loss and last saved an improvement at epoch 5. Early stopping used patience 10, so it did not stop this five-epoch run. |

**Training and validation loss**

Baseline training loss fell from 0.2186 in epoch 1 to 0.0699 in epochs 4 and 5. Validation loss moved from 0.0690 to approximately 0.0686 and was nearly flat after epoch 2.

![Training and validation binary cross-entropy over five epochs](report_figures/training-validation-loss.png)

**Validation precision–recall curve**

The saved curve has a single operating threshold. The precision at full recall is close to the observed positive label rate, consistent with the model assigning essentially the same score across the validation set. The diagonal segment connects that operating point to the plotting endpoint at zero recall and does not represent additional tested thresholds.

![Precision–recall plot from the internal validation set](report_figures/validation-precision-recall.png)

**Final Threshold and Explanation**

The threshold was **0.0131599185988307**, selected by maximizing F1 on the validation scores. A score at or above that threshold produced a positive flag.

| Internal validation metric | Recorded result |
|---|---:|
| Precision | 0.013 |
| Recall | 1.000 |
| F1 | 0.025 |

These results match the baseline of flagging every validation image. Because this split was used to select the checkpoint and threshold, the metrics are internal development results. External performance remains unmeasured.

**Comparison with a second training configuration**

The second run used frozen ImageNet VGG16 features from 96 × 96 inputs and trained a smaller classifier on 1,143 positive and 3,429 sampled negative training images. The best validation loss occurred at epoch 9, and training stopped at epoch 13. Both runs used the same 22,460 validation images.

| Metric | Baseline | Second run |
|---|---:|---:|
| Validation log loss | 0.06860 | 0.23567 |
| Precision | 1.28% | 3.04% |
| Recall | 100.00% | 11.46% |
| F1 | 0.02532 | 0.04807 |
| Decision threshold, rounded | 0.01316 | 0.40962 |

The second run had a higher F1 and detected 33 of 288 labeled positive images at its selected threshold. It also had higher validation loss and lower recall. The submission's inference notebook uses the baseline architecture, checkpoint, and threshold. [Training notebook](<Build and train model.ipynb>)

### 4. Databases

The source dataset was NIH ChestX-ray14. The model used PNG images from frontal digital chest radiography and their corresponding metadata. A split by patient ID held out 20% of patients, stratifying on whether a patient had at least one image labeled pneumonia. No patient appears in both splits. The recorded run retained the original class imbalance in both splits.

| Characteristic | Training dataset | Internal validation dataset |
|---|---:|---:|
| Patients | 24,644 | 6,161 |
| Images | 89,660 | 22,460 |
| Pneumonia-positive images | 1,143 (1.27%) | 288 (1.28%) |
| Pneumonia-negative images | 88,517 | 22,172 |
| Positive-to-negative image ratio | 1:77.4 | 1:77.0 |
| Recorded sex metadata (M / F images) | 49,942 / 39,718 | 13,398 / 9,062 |
| Age range after excluding ages above 120 | 1–95 years | 1–94 years |
| Median recorded age after exclusion | 49 years | 49 years |
| Frontal view (AP / PA images) | 35,692 / 53,968 | 9,118 / 13,342 |
| AP / PA images labeled pneumonia | 642 / 501 | 159 / 129 |

Thirteen training records and three validation records had recorded ages above 120. These ages were excluded from the descriptive age statistics. Their images remained in the model splits. Age, sex, and view counts above are image-level summaries, so patients with repeat exams can contribute more than once.

| Finding recorded alongside pneumonia | Training images | Validation images |
|---|---:|---:|
| Infiltration | 475 | 130 |
| Edema | 278 | 62 |
| Effusion | 220 | 49 |
| Atelectasis | 203 | 59 |
| Consolidation | 90 | 33 |

Each image could contribute to more than one co-occurrence count. [EDA notebook](EDA.ipynb) · [Training notebook](<Build and train model.ipynb>) · [NIH dataset documentation](data/README_CHESTXRAY.pdf)

### 5. Ground Truth

NIH extracted finding labels from radiology reports using natural language processing that identified disease mentions and accounted for negation and uncertainty. The resulting multilabel annotations made it possible to train on a large collection of images and analyze co-occurring findings. Each image was treated as positive when its label list included `Pneumonia` and as negative otherwise.

These annotations are a weak reference standard. Report wording, uncertain mentions, omissions, and extraction errors can affect the labels. The absence of a pneumonia label does not establish the clinical absence of pneumonia. The original reports are unavailable in the supplied dataset for case-level review. [NIH dataset documentation](data/README_CHESTXRAY.pdf) · [Wang et al., ChestX-ray8](data/ARXIV_V5_CHESTXRAY.pdf)

### 6. FDA Validation Plan

**Patient Population Description for FDA Validation Dataset**

Request a consecutive series of de-identified frontal digital chest radiographs from multiple clinical sites, independent of the NIH development data. Include adults aged 18–95 across sexes, emergency, inpatient, and outpatient settings, and AP and PA acquisitions. Include pneumonia-negative cases and common co-occurring or similar findings such as infiltration, edema, effusion, atelectasis, and consolidation. Prospectively define exclusions for unsupported modalities, body parts, and views. Keep a log of missing metadata and unsupported images. Measure the positive prevalence in the clinical cohort and account for repeat exams from the same patient in the analysis.

**Ground Truth Acquisition Methodology**

Have two radiologists independently review each examination with prespecified clinical information and without access to the model score. A third radiologist adjudicates disagreements. Use a written definition of image findings consistent with pneumonia, record indeterminate cases, and prespecify how they enter the primary and sensitivity analyses. To estimate reader performance against this standard, use a separate group of readers who did not adjudicate the reference labels.

**Algorithm Performance Standard**

Before external testing, lock the model, preprocessing, eligibility rules, and operating threshold. Use the pneumonia F1 score as the primary measure and report precision, recall, the confusion matrix, and confidence intervals overall and by relevant subgroups. Determine the sample size in advance from the expected clinical prevalence and the precision needed for the comparison.

For this course plan, the proposed success criterion is a lower 95% confidence bound of **at least 0.00** for the difference between model F1 and mean independent-reader F1 on the same cohort. Use patient-level resampling for the comparison. The course references Rajpurkar et al. as the basis for evaluating pneumonia performance against radiologists using F1. The proposed criterion applies to this study and does not assume that a published score transfers to a new cohort. [Course validation instructions](README.md) · [Rajpurkar et al., CheXNet](https://arxiv.org/pdf/1711.05225.pdf)
