# EEG Responses During Fear Learning

*A small EEG data analysis project exploring how neural responses to threat-associated and safety-associated stimuli change across learning stages.*

## 1. Overview

How does the brain respond differently to something associated with a threat compared to something associated with safety?

This project explores this question using electroencephalography (EEG) data from an existing human fear-conditioning study.

During fear conditioning, a previously neutral stimulus can become associated with an unpleasant event. This project examines EEG responses to two types of stimuli:

- **CS+ (threat-associated stimulus):** A stimulus associated with an unpleasant event.
- **CS− (safety-associated stimulus):** A stimulus not associated with that event.

I wanted to explore whether the difference between these responses changes as learning progresses.

Rather than collecting new EEG data, I worked with an existing publicly available dataset and performed a secondary analysis using Python.

## 2. Dataset

The project uses the EEG dataset accompanying the study:

**Learning Dynamics of Electrophysiological Brain Signals During Human Fear Conditioning**

The dataset was originally made available by Sperl and colleagues through Zenodo.

- Participants in the dataset: 21
- Original dataset variables: 5,271
- EEG measure: Event-related potential (ERP) mean amplitude
- Selected time window: 468–820 ms
- Electrode/region and component: As defined in the original dataset; these were not independently identified in this analysis.

**Original dataset:** [Sperl et al. — Open Data and Materials](https://doi.org/10.5281/zenodo.4308063)

The original study and its accompanying materials should be consulted for the experimental design and data collection details.

## 3. Research Question

The main question was:

**How does the difference between CS+ and CS− EEG responses change across different stages of fear acquisition?**

Four stages were examined:

1. Before learning
2. Trials 1–5
3. Trials 6–10
4. Trials 11–15

For each stage, I extracted the mean EEG amplitude for both conditions.

I also calculated the difference:

CS+ response − CS− response

This difference was used to examine how the separation between threat-associated and safety-associated responses changed across learning.

## 4. Methodology

### Data extraction and preparation

The original data was provided in SPSS format (`.sav`).

I used Python and Pyreadstat to load the dataset and identify the EEG variables corresponding to the selected learning stages and conditions.

The following steps were performed:

- Identified the relevant EEG variables.
- Extracted CS+ and CS− responses for all four stages.
- Converted the selected measurements into numerical values.
- Calculated the difference between CS+ and CS− responses.
- Checked for missing values in the selected analysis variables.

All 21 participants had complete values for the selected variables.

### Descriptive statistics

For each learning stage and condition, I calculated:

- Mean EEG amplitude
- Standard deviation
- Number of participants

### Statistical analysis

The following statistical tests were used:

**1. Paired t-tests**

Paired t-tests were used to compare CS+ and CS− responses within each learning stage.

**2. Holm correction**

Holm correction was applied to the four paired comparisons to account for multiple testing.

**3. Friedman test**

A Friedman test was used to examine whether the CS+ minus CS− difference changed across the four learning stages.

### Visualisation

Three types of plots were generated:

- Mean EEG responses for CS+ and CS− across learning stages, with standard error bars.
- Mean difference between CS+ and CS− responses across stages.
- Individual participant differences alongside the group average.

## 5. Results and Observations

### 5.1 Descriptive statistics

The mean EEG amplitudes showed different patterns for the two conditions across the learning stages.

| Learning stage | CS+ mean | CS− mean |
|---|---:|---:|
| Before learning | 2.339 | 2.714 |
| Trials 1–5 | 3.909 | 3.189 |
| Trials 6–10 | 4.164 | 2.470 |
| Trials 11–15 | 4.250 | 2.479 |

Each comparison included 21 participants.

The difference between the two conditions was negative before learning and positive during the acquisition stages.

### 5.2 Neural responses across learning stages

The following graph compares the mean EEG amplitudes for CS+ and CS− across the four stages.

![EEG responses across learning stages](figures/eeglearningcomparison.png)

The difference between the two responses became more positive during the later learning stages.

### 5.3 Difference between threat and safety responses

| Learning stage | Mean CS+ minus CS− difference |
|---|---:|
| Before learning | -0.375 |
| Trials 1–5 | 0.720 |
| Trials 6–10 | 1.694 |
| Trials 11–15 | 1.771 |

![Threat and safety response differences](figures/threatsafetydifference.png)

The largest mean differences were observed during Trials 6–10 and Trials 11–15.

### 5.4 Paired statistical comparisons

Paired t-tests were performed separately for each learning stage.

| Learning stage | t-statistic | Original p-value | Holm-adjusted p-value |
|---|---:|---:|---:|
| Before learning | -1.077 | 0.2941 | 0.3096 |
| Trials 1–5 | 1.479 | 0.1548 | 0.3096 |
| Trials 6–10 | 3.072 | 0.0060 | 0.0180 |
| Trials 11–15 | 3.677 | 0.0015 | 0.0060 |

After Holm correction, the differences were statistically significant during:

- Trials 6–10
- Trials 11–15

The earlier comparisons did not reach statistical significance after correction.

### 5.5 Friedman test

The Friedman test was performed on the CS+ minus CS− differences across all four learning stages.

| Statistic | Value |
|---|---:|
| Participants | 21 |
| Friedman statistic | 12.600 |
| Degrees of freedom | 3 |
| p-value | 0.0056 |

The result suggests that the differences between CS+ and CS− responses were not identical across all four learning stages.

This is an overall comparison and does not independently establish which stages differ from one another.

### 5.6 Individual participant variation

I also plotted the differences for individual participants alongside the group average.

![Individual participant responses](figures/individualresponses.png)

Although the group average showed an increasing difference during the later stages, individual participant responses varied.

This was useful in understanding that group-level patterns do not necessarily describe every participant equally well.

## 6. Limitations

There are several limitations to this analysis.

- **Small sample:** The analysis included only 21 participants, which limits how confidently the findings can be generalised.
- **Secondary analysis:** The data came from an existing experiment. I did not conduct the experiment or collect the EEG recordings.
- **Limited EEG measure:** The analysis focused on one ERP time window (468–820 ms), rather than examining all possible EEG responses.
- **Group-level interpretation:** The averages do not capture the full variation between individual participants.
- **Association, not causation:** Changes in EEG responses do not by themselves explain the underlying psychological or biological mechanisms of fear learning.

The findings should therefore be understood as patterns within this dataset rather than universal conclusions about fear or anxiety.

## 7. Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy
- Pyreadstat

## 8. Repository Contents

| File | Description |
|---|---|
| `Predictive_Brain.ipynb` | Main analysis notebook |
| `figures/` | Generated EEG visualisations |
| `results/` | Descriptive statistics and statistical results |

## 9. Running the Project

The notebook can be run using Google Colab.

1. Download or clone this repository.
2. Open `EEG_Fear_Learning_Analysis.ipynb` in Google Colab.
3. Run the installation cell.
4. Upload the original SPSS dataset (`.sav`) when prompted.
5. Run the remaining cells sequentially.

The notebook generates the cleaned analysis data, descriptive statistics, statistical test results and visualisations.

The original dataset is available through the Zenodo repository linked above.

## 10. Reference

Sperl, M. F. J., Wroblewski, A., Mueller, M., Straube, B., & Mueller, E. M. (2021). Learning Dynamics of Electrophysiological Brain Signals During Human Fear Conditioning. *NeuroImage, 226*, 117569.

https://doi.org/10.1016/j.neuroimage.2020.117569

Dataset and supplementary materials:

https://doi.org/10.5281/zenodo.4308063
