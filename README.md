# CS 419 — Post-earthquake change detection

Group: Ali Yılmaz, Furkan Gönen, Mehmet Ali Bağıbala, Pelin Durukan, Zeynep Okkıran.

Paired satellite images are compared inside known building polygons. Five scores are computed separately, then combined once, with weights chosen on non-earthquake events. Mexico City and Palu are scored once, after those weights are frozen.

The images are the xView2 challenge training set. They are not stored in this repository. Place that download next to this folder, as `../Dataset`, and do not commit it.

On this machine the training release is `../Dataset/train`. Each pair is `images/{id}_pre_disaster.png`, `images/{id}_post_disaster.png`, and `labels/{id}_post_disaster.json`. Pixel polygons are the `xy` entries of that JSON. The progress notebook does not read Mexico City or Palu.

Correlation loss for the progress report is [src/correlation_loss.ipynb](src/correlation_loss.ipynb). It copies the preprocessing below and scores luminance correlation on 13 practice pairs. Each score writes under its own folder, with `progress/` for the midpoint run and `final/` for the later full pass:

```
outputs/correlation_loss/progress/tables/
outputs/correlation_loss/progress/figures/
outputs/correlation_loss/final/tables/
outputs/correlation_loss/final/figures/
outputs/change_vector/...
outputs/morphology/...
outputs/lab_histogram/...
outputs/texture_contrast/...
outputs/fusion/final/...
```

`tables/` holds the CSV and the metrics file. `figures/` holds the PNGs. The CSV columns stay `image_id`, `building_id`, `score`, and `n_pixels`, so the tables can be joined after every score has finished. This notebook fills `outputs/correlation_loss/progress/` only.

OpenCV is not in the system Python. The environment is the same stack as Lab 1. Run the notebook from this folder or from `src/`:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute src/correlation_loss.ipynb --inplace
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

Read this section for the order of work. Gate 1 runs in parallel, and nobody waits. Gate 2 starts when all five practice CSVs are on disk, and those four experiments also run in parallel. Gate 3 starts when Ali's frozen file is on disk.

The 13-pair F1 table stays in the final report as an in-sample diagnostic. Those cuts were chosen on the same 878 buildings. The minimum and the target use the one earthquake pass of the fused score. Every score uses the post-disaster `xy` polygons: the project grades known building footprints.

Practice events, Gate 1 only: `santa-rosa-wildfire`, `socal-fire`, `hurricane-matthew`, `hurricane-michael`, `hurricane-harvey`, `hurricane-florence`, `midwest-flooding`, `guatemala-volcano`.

Evaluation events, Gate 3 only: `mexico-earthquake`, `palu-tsunami`.

Split, used by every Gate 2 script: take the numeric suffix of `image_id` and reduce it modulo 10. Remainder 0 through 6 is the fit split. Remainder 7, 8, or 9 is the holdout. Example: `santa-rosa-wildfire_00000006` is fit, `santa-rosa-wildfire_00000007` is holdout. Weights and cuts are fit on the fit split. The holdout is scored once with that frozen choice.

Shared selection rule, used by Ali, Furkan, Mehmet Ali, and Pelin. Z-score each score column with the mean and standard deviation of the rows being fit. Search nonnegative weights that sum to 1, in steps of 0.1. For each weight vector, search three ordered cuts that map the weighted sum to no damage, minor damage, major damage, and destroyed. Keep the vector with the highest destroyed-versus-rest F1 whose undamaged false-positive rate is at most 0.25 on the low-damage events inside the rows being fit. A false positive is an undamaged building called minor, major, or destroyed. For the official fusion those low-damage events are Midwest flooding, Guatemala, and Southern California fire. On the holdout, if the undamaged false-positive rate is above 0.25, raise the lowest cut until it meets the cap, and leave the weights as fit. The official vector is the one Ali fits on the pooled practice fit split. The other Gate 2 tables are reported beside it. Guatemala has 25 destroyed buildings, so it stays inside that pooled fit and is not its own hazard fit.

Practice CSV columns, every score: `image_id`, `building_id`, `score`, `n_pixels`. Write them here:

```
outputs/correlation_loss/final/tables/correlation_practice.csv
outputs/change_vector/final/tables/change_vector_practice.csv
outputs/morphology/final/tables/morphology_practice.csv
outputs/lab_histogram/final/tables/lab_histogram_practice.csv
outputs/texture_contrast/final/tables/texture_practice.csv
```

While a Gate 1 run is going, a person may write their Gate 2 script and try it on the existing 13-pair CSVs under `outputs/*/progress/tables/`. That trial checks that the join and the columns work. The official weights, cuts, and tables come from the five practice CSVs above.

### Ali

**Now. Wait for nobody.** Run correlation loss on the eight practice events. Same score as the progress notebook: luminance inside the polygon, `1 - r`, flat-patch rule included. Write `outputs/correlation_loss/final/tables/correlation_practice.csv`. During that run, write the fusion script and the format of `outputs/fusion/final/frozen_params.txt`, and try the script on the 13-pair tables as a code check.

**Start when all five `*_practice.csv` files exist.** Join them on `image_id` and `building_id`. Fit the shared selection rule on the pooled practice fit split. Fit a Gaussian Bayes rule on the same five z-scored columns, using class counts from the fit split, and move its destroyed cut until the same false-positive cap holds. Score the holdout once. If the holdout undamaged false-positive rate is above 0.25, raise the lowest cut only. Write `outputs/fusion/final/frozen_params.txt` with the five weights, the five fit-split means, the five fit-split standard deviations, and the three cuts. Write the holdout metrics beside that file. This file is the freeze. Tell the group when it is written, so Furkan can add the official row and Gate 3 can start.

**Start when `frozen_params.txt` exists.** Run correlation loss once on `mexico-earthquake` and `palu-tsunami`. Write `outputs/correlation_loss/final/tables/correlation_evaluation.csv` with the same four columns. Leave the score as it was on the practice run.

**Start when Zeynep's evaluation table exists.** Draft the metrics section from the holdout metrics and from that table. If the fused score misses the minimum, run one published network once, unchanged, and put it in a separate column.

### Furkan

**Now. Wait for nobody.** Run change-vector magnitude on the eight practice events. The score is the mean color-difference length inside the polygon. Write `outputs/change_vector/final/tables/change_vector_practice.csv`.

**Start when all five `*_practice.csv` files exist.** On the holdout, using the shared selection rule fit only on the fit split, write a comparison table with one row per item: each of the five scores alone, an equal-weight sum (each weight 0.2), and unaligned intensity differencing. Columns: destroyed-versus-rest F1, precision, recall, undamaged false-positive rate. Save it under `outputs/change_vector/final/tables/`. **When `frozen_params.txt` exists,** add one row for the official fusion, using Ali's weights and cuts, scored on the same holdout buildings. Draft the baseline section from that table.

**Start when `frozen_params.txt` exists.** Run change-vector magnitude once on `mexico-earthquake` and `palu-tsunami`. Write `outputs/change_vector/final/tables/change_vector_evaluation.csv`.

**Start when the five `*_evaluation.csv` files and Zeynep's grades exist.** Draw one practice destruction, one practice false-alarm case, one Mexico City pair, and one Palu pair, with all five scores on the same footprints. Draft the figure discussion.

### Mehmet Ali

**Now. Wait for nobody.** Run GLCM texture contrast on the eight practice events: luminance inside the polygon, 8 gray levels, distance 1, averaged over 0°, 45°, 90°, and 135°, score equal to the absolute difference of that contrast. Write `outputs/texture_contrast/final/tables/texture_practice.csv`. Keep `n_pixels` filled.

**Start when all five `*_practice.csv` files exist.** Run the shared selection rule six times: the full five-score fusion, then five leave-one-cue-out fusions. Fit each one on the fit split and score it once on the holdout. The table columns are destroyed-versus-rest F1 and undamaged false-positive rate. Write which dropped cue changes those two numbers. Save the table under `outputs/texture_contrast/final/tables/`. The rank correlations in the progress report are the reason this table exists. The table itself is the result that goes in the report.

**Start when `frozen_params.txt` exists.** Run texture contrast once on `mexico-earthquake` and `palu-tsunami`. Write `outputs/texture_contrast/final/tables/texture_evaluation.csv`.

**Start when Zeynep's per-building grades exist.** On the original un-eroded polygons, sum the geotransform ground area of buildings graded major or destroyed, and compare it with the ground area of the ground-truth major and destroyed polygons. Report the mean absolute percentage error on Palu and on the pooled evaluation. Print Mexico City beside them. Print the area intersection-over-union of those two polygon sets the same way. Note buildings whose pixel count is too small for a stable GLCM.

### Pelin

**Now. Wait for nobody.** Run the Lab histogram distance on the eight practice events. Chi-square distance of the 8-bin `a` and `b` histograms inside the polygon, lightness left out. Write `outputs/lab_histogram/final/tables/lab_histogram_practice.csv`. The shared preprocessing and the modulo-10 split stay the ones already in the notebooks.

**Start when all five `*_practice.csv` files exist.** Fit the shared selection rule three times, each time using only that family's fit-split rows: fire (`santa-rosa-wildfire`, `socal-fire`), wind (`hurricane-matthew`, `hurricane-michael`, `hurricane-harvey`, `hurricane-florence`), and flood (`midwest-flooding`). Score each fitted vector on the other families' holdout rows. Write the three weight vectors and the change in destroyed-versus-rest F1 and undamaged false-positive rate. Save the table under `outputs/lab_histogram/final/tables/`, and draft it in the same place as Ali's official weights. Guatemala stays in Ali's pooled fit.

**Start when `frozen_params.txt` exists.** Run the Lab score once on `mexico-earthquake` and `palu-tsunami`. Write `outputs/lab_histogram/final/tables/lab_histogram_evaluation.csv`.

### Zeynep

**Now. Wait for nobody.** Run the morphological profile on the eight practice events: white and black disk top-hats at radii 1, 2, and 4, white and black area top-hats at 16 pixels, score equal to the mean absolute residual difference inside the polygon. The sizes stay 1, 2, 4, and 16. Write `outputs/morphology/final/tables/morphology_practice.csv`. From the practice images, draft what those sizes caught and what they missed.

**As soon as the practice image list exists, including during Gate 1.** Check that every holdout id (numeric suffix modulo 10 in 7, 8, 9) is absent from the fit list. Draft two paragraphs for the final report. The footprint paragraph says the scores use the post-disaster `xy` polygons and grade known footprints. The Mexico City paragraph says that city has 2 destroyed buildings, so any destroyed F1 there is printed with the contingency counts; the required Mexico City number is the undamaged false-positive rate; destroyed-versus-rest F1 is required on Palu and on the pooled evaluation; Palu is an earthquake followed by a tsunami, and that sentence sits next to the Palu number.

**Start when `frozen_params.txt` exists and all five `*_evaluation.csv` files exist.** Wait for both. Join the five evaluation scores to the post-disaster labels. Apply Ali's weights, means, standard deviations, and cuts once. Write `outputs/fusion/final/evaluation_table.txt` for Palu, for Mexico City, and for the pool, with Mexico City contingency counts beside the F1. Per-building grades from this pass are what Mehmet Ali uses for area.

### After the earthquake table

The minimum on that fused pass is destroyed-versus-rest F1 of 0.35, major-or-destroyed F1 of 0.40, Mexico City undamaged false-positive rate at most 0.25, and area error at most 50% on Palu and on the pooled set. The aim is 0.60, 0.60, a false-positive rate of at most 0.10, area error at most 30% on those sets, and four-class macro F1 of 0.35. The macro figure has no minimum. Holdout numbers are reported with the earthquake table. The earthquake table is the one the minimum and the target refer to.
