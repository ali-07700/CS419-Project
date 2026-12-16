# CS 419 — Post-earthquake change detection

Group: Ali Yılmaz, Furkan Gönen, Mehmet Ali Bağıbala, Pelin Durukan, Zeynep Okkıran.

Paired satellite images are compared inside known building polygons. Five scores are computed separately, then combined once, with weights chosen on non-earthquake events. Mexico City and Palu are scored once, after those weights are frozen.

The images are the xView2 challenge training set. They are not stored in this repository. Place that download next to this folder, as `../Dataset`, and do not commit it.

On this machine the training release is `../Dataset/train`. Each pair is `images/{id}_pre_disaster.png`, `images/{id}_post_disaster.png`, and `labels/{id}_post_disaster.json`. Pixel polygons are the `xy` entries of that JSON. The progress notebook does not read Mexico City or Palu.

Each technique has its own folder under `src/` and under `outputs/`. Inside that folder, `progress/` is the 13-pair midpoint and `final/` is the later full pass. The aim tree is at the end of this file.

`tables/` holds the CSV and the metrics file. `figures/` holds the PNGs. The CSV columns stay `image_id`, `building_id`, `score`, and `n_pixels`, so the tables can be joined after every score has finished.

OpenCV is not in the system Python. The environment is the same stack as Lab 1. Run the notebook from this folder or from `src/`:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute src/correlation_loss/progress/correlation_loss.ipynb --inplace
```

If the data are not at `../Dataset/train`, set `XVIEW2_ROOT` to the `train` directory. For Colab, zip only those 13 pairs so the archive still contains `train/images` and `train/labels`, unzip it, and point `XVIEW2_ROOT` at that `train` folder. The full training set stays on the local disk.

The notebook already contains an executed run, so opening it shows the figures and the partial table. Re-running it needs Jupyter as well as the packages in `requirements.txt`.

Each score stays independent and follows the same contract. The score reads a pre-event image, a post-event image, and the post-disaster polygons. It does not read another score and it does not read the damage label. It writes a CSV with `image_id`, `building_id`, `score`, and `n_pixels`. A higher score means a larger apparent change.

Pelin Durukan writes the preprocessing once, and every other script copies it. The post-event image is histogram-matched to the pre-event image, channel by channel, with 256 bins. Very dark, smooth pixels are left out of that match. Around a polygon whose short side is at least 12 pixels, the post-event patch is shifted by normalized cross-correlation over at most 4 pixels. The polygon is then eroded by one pixel. If fewer than 40 pixels remain, the original polygon is used. She also writes the 70/30 practice split: image number modulo 10, with 0–6 in the fit split and 7–9 in the holdout.

The five scripts stay independent. The order of work after the progress report is the next section. Each person can read their own block for when to start, what to wait for, and what file to write.

## Before the progress report

The run can be incomplete. The group agrees on one shared subset of practice pairs, large enough to grade buildings and to compute a destroyed-versus-rest F1 and an undamaged false-positive rate. It does not have to cover every practice event. Each person reports their own score. A score that is not ready yet stays blank. The caption says the run is incomplete and is not the evaluation. The scores are not weighted together yet. Mexico City and Palu stay out of this table.

- **Ali Yılmaz — correlation loss.** On luminance inside the polygon, the score is one minus the Pearson correlation. Because the correlation lies between −1 and 1, the score lies between 0 and 2 and is not clamped to the range from 0 to 1. Two flat patches score 0. A flat patch paired with a textured one scores 2. He runs it on the shared subset and writes that section. He does not weight the other scores yet.
- **Furkan Gönen — change-vector magnitude.** The score is the mean of the color-difference length inside the polygon. He runs it on the shared subset and draws those pairs: pre-event, post-event, and the magnitude, with polygons on top. One pair should show a real loss. One should show an intact building with a shadow or a shift.
- **Mehmet Ali Bağıbala — texture contrast.** Luminance inside the polygon, 8 gray levels, GLCM contrast at one pixel, averaged over 0°, 45°, 90°, and 135°. The score is the absolute difference of that contrast. He runs it on the shared subset, counts buildings under 40 pixels, and checks the square-meter area formula on two images from the subset.
- **Pelin Durukan — Lab histogram distance and the shared preprocessing.** Chi-square distance between 8-bin histograms of the `a` and `b` channels inside the polygon. Lightness is left out. She also writes the preprocessing steps and the practice split. She runs the histogram score on the shared subset and reports that number. She does not fit weights.
- **Zeynep Okkıran — morphological profile.** White and black disk top-hats at radii 1, 2, and 4 pixels, and white and black area top-hats at 16 pixels. The white area top-hat is the image minus its area opening, and the black area top-hat is the area closing minus the image. The score is the mean of the absolute differences of those residuals inside the polygon. The sizes stay fixed. She runs it on the shared subset and shows it on the same pairs.

## Between the progress report and the final report

Five parts, one person each, in this order: Ali, Zeynep, Furkan, Pelin, Mehmet Ali. A person starts when the previous person's files are written, does the whole part below, and is finished. The next person picks up from those files.

Practice events: `santa-rosa-wildfire`, `socal-fire`, `hurricane-matthew`, `hurricane-michael`, `hurricane-harvey`, `hurricane-florence`, `midwest-flooding`, `guatemala-volcano`.

Earthquake events: `mexico-earthquake`, `palu-tsunami`.

CSV columns for every score: `image_id`, `building_id`, `score`, `n_pixels`. Split: numeric suffix of `image_id` modulo 10, with 0–6 fit and 7–9 holdout. Z-score on the fit rows. Nonnegative weights in steps of 0.1 that sum to 1, and three ordered cuts. Keep the highest destroyed-versus-rest F1 whose undamaged false-positive rate is at most 0.25 on Midwest flooding, Guatemala, and Southern California fire inside the rows being fit. Cuts come from the full fit split. The holdout is scored once. Polygons are the post-disaster `xy` entries.

The 13-pair F1 stays the midpoint diagnostic. Leave-one-out, the single-cue and equal-weight baselines, unaligned differencing, and the fire/wind/flood fits are the checks on fusion and on non-earthquake weights. Earthquake scores start only after `frozen_params.txt` is written. Mexico City has 2 destroyed buildings, so the metrics file prints the destroyed counts beside the F1.

The minimum on that fused pass is a destroyed-versus-rest F1 of 0.35, a major-or-destroyed F1 of 0.40, a Mexico City undamaged false-positive rate of at most 0.25, and an area error of at most 50% on Palu and on the pooled set. The aim is 0.60, 0.60, a false-positive rate of at most 0.10, an area error of at most 30% on those sets, and a four-class macro F1 of 0.35. The macro figure has no minimum.

### Ali

Start now.

Run these notebooks, in any order. Each one is the progress notebook for that score, pointed at the eight practice events and at `outputs/<technique>/final/`:

- `src/fusion/final/practice_split.ipynb`
- `src/change_vector/final/change_vector.ipynb`
- `src/texture_contrast/final/texture_contrast.ipynb`
- `src/morphology/final/morphological_profile.ipynb`

They write:

- `outputs/morphology/final/tables/morphology_practice.csv`
- `outputs/texture_contrast/final/tables/texture_practice.csv`
- `outputs/change_vector/final/tables/change_vector_practice.csv`
- `outputs/fusion/final/practice_split.csv` with `image_id` and `split`

Each score also writes a metrics file and the same figures as the progress run: class boxplot, event bars, histogram, threshold curve, and destroyed and intact examples. Those files are under `outputs/<score>/final/tables/` and `outputs/<score>/final/figures/`. The descriptive cut in the metrics file is not `frozen_params.txt`.

Ali is finished when those four files are written.

### Zeynep

These notebooks are finished. They score the eight practice events, join the five practice scores, fit the official fusion and the Gaussian Bayes column on the fit split, and score the holdout once:

- `src/lab_histogram/final/lab_histogram.ipynb`
- `src/correlation_loss/final/correlation_loss.ipynb`
- `src/fusion/final/fusion_fit.ipynb`

The files they wrote are:

- `outputs/lab_histogram/final/tables/lab_histogram_practice.csv`
- `outputs/correlation_loss/final/tables/correlation_practice.csv`
- `outputs/fusion/final/practice_joined.csv`
- `outputs/fusion/final/frozen_params.txt` with the five weights, five fit means, five fit standard deviations, and three cuts
- `outputs/fusion/final/fusion_holdout.txt`

The frozen weights are morphology 0.5, correlation loss 0.3, Lab 0.2, and zero on change-vector and texture. The holdout undamaged false-positive rate is 0.2167, so the lowest cut stayed as fit. Holdout destroyed F1 is 0.4444. That number is the practice holdout check. It is not the earthquake minimum or target. Later parts use this frozen file as it stands. Mexico City and Palu were not opened.

### Furkan

Start when Zeynep's files are written.

On `practice_joined.csv`, run five leave-one-out fits, one per dropped score, with the same rule on the fit split and one holdout score each. Write `outputs/fusion/final/loo.csv` with columns `dropped`, `destroyed_f1`, `precision`, `recall`, `undamaged_fpr`.

On the same table, write `outputs/fusion/final/holdout_baselines.csv`: each of the five scores alone, and an equal-weight sum with each weight 0.2. Columns: `model`, `destroyed_f1`, `precision`, `recall`, `undamaged_fpr`.

Run unaligned intensity differencing on the eight practice events. Write `outputs/change_vector/final/tables/differencing_practice.csv`.

Run change-vector magnitude on `mexico-earthquake` and `palu-tsunami`. Write `outputs/change_vector/final/tables/change_vector_evaluation.csv`.

Furkan is finished when those four files are written.

### Pelin

Start when Furkan's four files are written.

Fit the same rule three times on fit-split rows only: fire (`santa-rosa-wildfire`, `socal-fire`), wind (the four hurricanes), and flood (`midwest-flooding`). Score each vector on the other families' holdout rows. Write `outputs/fusion/final/hazard_transfer.csv`. Guatemala stays inside the pooled fit.

Run correlation loss and the Lab histogram distance on `mexico-earthquake` and `palu-tsunami`. Write:

- `outputs/correlation_loss/final/tables/correlation_evaluation.csv`
- `outputs/lab_histogram/final/tables/lab_histogram_evaluation.csv`

Pelin is finished when those files are written.

### Mehmet Ali

Start when Pelin's files are written.

Run GLCM texture contrast and the morphological profile on `mexico-earthquake` and `palu-tsunami`. Write:

- `outputs/texture_contrast/final/tables/texture_evaluation.csv`
- `outputs/morphology/final/tables/morphology_evaluation.csv`

Apply `frozen_params.txt` once to the five evaluation CSVs. Write `outputs/fusion/final/evaluation_metrics.txt` for Palu, for Mexico City, and for the pool, with Mexico City destroyed counts beside the F1. Write the area error on Palu and on the pooled evaluation, Mexico City beside them, and the area IoU, on the original un-eroded polygons.

Mehmet Ali is finished when those files are written.

## Where code and results go

```
outputs/
  change_vector/progress/tables
  change_vector/progress/figures
  change_vector/final/tables
  change_vector/final/figures
  texture_contrast/progress/tables
  texture_contrast/progress/figures
  texture_contrast/final/tables
  texture_contrast/final/figures
  morphology/progress/tables
  morphology/progress/figures
  morphology/final/tables
  morphology/final/figures
  lab_histogram/progress/tables
  lab_histogram/progress/figures
  lab_histogram/final/tables
  lab_histogram/final/figures
  correlation_loss/progress/tables
  correlation_loss/progress/figures
  correlation_loss/final/tables
  correlation_loss/final/figures
  fusion/final/practice_split.csv
  fusion/final/practice_joined.csv
  fusion/final/frozen_params.txt
  fusion/final/fusion_holdout.txt
  fusion/final/tables
  fusion/final/figures
src/
  change_vector/progress/change_vector.ipynb
  change_vector/final/change_vector.ipynb
  texture_contrast/progress/texture_contrast.ipynb
  texture_contrast/final/texture_contrast.ipynb
  morphology/progress/morphological_profile.ipynb
  morphology/final/morphological_profile.ipynb
  lab_histogram/progress/lab_histogram.ipynb
  lab_histogram/final/lab_histogram.ipynb
  correlation_loss/progress/correlation_loss.ipynb
  correlation_loss/final/correlation_loss.ipynb
  data_check/progress/data_check.ipynb
  comparison/progress/progress_comparison.ipynb
  fusion/final/practice_split.ipynb
  fusion/final/fusion_fit.ipynb
```

`tables/` holds the CSV and the metrics file. `figures/` holds the PNGs. `practice_split.csv`, `practice_joined.csv`, `frozen_params.txt`, and `fusion_holdout.txt` are written directly in `outputs/fusion/final/`.
