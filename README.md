# Cell Composition and Epigenetic Age in Saliva: A Simulation Study

A small Google Colab project on a problem raised in the paper "Not all saliva samples are equal: the role of cellular heterogeneity in DNA methylation and epigenetic age analyses with biological and psychosocial factors" (Chan et al.). It also relates to the question of how early family stress is linked to epigenetic age in children.

## Overview

Saliva is a mix of epithelial and immune cells, and the mix differs from child to child. If epigenetic clocks are trained on one tissue and applied to saliva, differences in cell composition can shift the predicted age. When family stress is also linked to cell composition, this can create a false link between stress and epigenetic age acceleration. This project simulates that problem and tests a simple fix.

## Method

- Synthetic methylation data for 300 CpG sites, built as a mixture of two cell-type reference profiles plus an age effect and noise. Some age-related sites overlap with cell-type sites, as in real data.
- An elastic net clock trained on a sample with a narrow cell mix, then applied to saliva-like samples with a wide cell mix.
- Epigenetic age acceleration defined as the residual of predicted age on chronological age.
- Reference-based deconvolution to estimate each sample's immune cell fraction from methylation.
- Three scenarios with 300 simulated studies each: no true effect with confounding, a true effect of 0.3 years per SD of stress with confounding, and a true effect without confounding. Each is analyzed with and without adjusting for the estimated cell fraction.

## Added contribution

The notebook also compares three ways to handle cell composition as confounding gets stronger, using the false positive rate when there is no true effect: no adjustment, adjustment for the estimated immune cell fraction, and a clock trained on samples with varied cell mixes. It also includes a small reusable function, `composition_check`, that tests whether age acceleration is correlated with estimated cell composition and warns when adjustment is needed.

## Results

With no true effect but confounding, the unadjusted model found a significant stress effect in 99.7% of studies (a false positive). After adjusting for the estimated cell fraction, the rate fell to 7.0%, close to the expected 5%. With a true effect and confounding, the unadjusted estimate was biased down (0.20 years per SD against a true 0.30), and the adjusted estimate was close to the truth (0.28). Without confounding, both models agreed (0.29).

Across confounding strengths, the unadjusted false positive rate rose from about 6% to 100%. Adjusting for the estimated cell fraction kept it between 3% and 5% throughout. The clock trained on varied cell mixes helped but was not enough, with the rate reaching 20% at the strongest confounding. In an example run, `composition_check` flagged the confounded study (r = -0.37) and not the unconfounded one (r = -0.10).

## Why it matters

Studies that link early adversity to epigenetic age in children often use saliva because it is easy to collect in community settings, including rural and low-income ones. If cell composition is not handled, such studies can report associations that come from the sample type and not from biology. Adjusting for estimated cell fraction is a cheap step that removed the bias here, and the diagnostic gives researchers a quick way to see whether they need it.

## Files

- `saliva_cell_composition_epigenetic_age.ipynb`: the full notebook (numpy, scipy, scikit-learn, matplotlib).

## Note

All data are synthetic. The model uses two cell types, known reference profiles and low noise, so it is far simpler than real saliva methylation data. The results show why the adjustment matters, not how large the problem is in real samples. A next step would be to repeat the analysis on public saliva methylation data with reference panels designed for saliva.

## References

- M. H. Chan et al. Not all saliva samples are equal: the role of cellular heterogeneity in DNA methylation and epigenetic age analyses with biological and psychosocial factors. Psychoneuroendocrinology, 2026.
