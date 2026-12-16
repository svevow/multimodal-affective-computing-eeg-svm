# Modality face off: Detecting affect by analyzing electroencephalography and facial expressions

**Author:** Svevo de Weert  
**Degree:** M.Sc. Thesis — Communication and Information Sciences (Specialization: Human Aspects of Information Technology)  
**Institution:** Tilburg University, Faculty of Humanities, Tilburg, The Netherlands  
**Supervisor:** prof. dr. M.M. Louwerse · **Second Reader:** M. Alimardani, Ph.D.  
**Date:** December 2017  

- **Full Thesis PDF:** [Download / View PDF](./Multimodal-Affective-Computing-EEG-Facial-SVM-Thesis-Svevo-de-Weert.pdf)
- **Official University Repository:** [Tilburg University Research Portal (`arno.uvt.nl`)](https://arno.uvt.nl/show.cgi?fid=146673)

---

## Executive Summary & Abstract

This thesis investigates **multimodal affective computing** by comparing and fusing physiological brain-activity signals (electroencephalography, EEG) and behavioral facial expression signals for discrete emotion recognition. Framing the problem as a supervised machine learning classification task across five discrete affective states (**fear, amusement, disgust, sadness, and neutral**), the study evaluates unimodal and feature-level fused Support Vector Machine (SVM) models on temporally aligned, naturalistic emotion-elicitation data.

> **Abstract:**  
> In this thesis, emotion recognition performance through encephalogram (EEG) analysis is compared to the more established performance of facial expression analysis. An experiment was conducted to assess recognition performance of five discrete affective states (fear, amusement, disgust, sadness, and neutral). Participants were shown emotion-eliciting movie fragments while their EEG and facial expressions were recorded. The EEG modality was able to detect the emotions only to a limited extent and significantly underperformed compared to the face modality. The combination of modalities, however, significantly outperformed both the individual modalities. These findings (1) contribute to our knowledge of the added value of EEG to facial expression recognition and (2) encourage future research to take a multimodal approach.

---

## Research Questions

1. How well does EEG analysis perform in discrete emotion recognition?
2. How does the performance of EEG compare to facial expression analysis in recognizing affect?
3. To what extent does the combination of modalities (EEG and facial expression analysis) increase the performance of emotion classification?

---

## Experimental Setup & Dataset

- **Participants:** 27 Tilburg University students (16 men, 11 women, aged 18–27, volunteers). After excluding 3 participants with missing video recordings and 1 participant with missing EEG data due to collection errors, 23 participants were included in the classification analyses.
- **Design:** Within-subjects design in a soundproof booth. Each participant viewed 5 emotion-eliciting film clips in counterbalanced order, separated by a neutral maze-solving filler task (Boström, 2010) to conceal the study's aim and restore a neutral baseline.
- **Stimuli** (selected from Gabert-Quillen et al., 2015):
  - **Amusement:** *The Hangover* (2009) — 5:47
  - **Disgust:** *Van Wilder* (2002) — 3:07
  - **Sadness:** *The Shawshank Redemption* (1994) — 4:14
  - **Neutral:** *Pride & Prejudice* (2005) — 1:37
  - **Fear:** *The Ring* (2002) — 2:45
- **Sensors & Acquisition:**
  - **EEG:** Emotiv EPOC wireless headset (14 channels: AF3, F7, F3, FC5, T7, P7, O1, O2, P8, T8, FC6, F4, F8, AF4; CMS/DRL references at P3/P4), sampled via EmoState Logger SDK at 9 rows/s.
  - **Facial Video:** Qconferencing Ex'ovision camera recorded at 15 fps and processed using the Computer Expression Recognition Toolbox (CERT; Littlewort et al., 2011). 3.85% of video frames could not be recognized by CERT and were coded as missing values.

---

## Feature Engineering & Multimodal Fusion

- **EEG Features (Emotiv, continuous `[0, 1]`):**
  - `Short-Term Excitement`
  - `Long-Term Excitement`
  - `Engagement / Boredom`
- **Facial Expression Features (CERT, continuous `[0, 1]`):**
  - 20 Facial Action Coding System (FACS) Action Units: AU `1, 2, 4, 5, 6, 7, 9, 10, 12, 14, 15, 17, 18, 20, 23, 24, 25, 26, 28, 45`
  - Basic emotion posterior probabilities: `Anger, Contempt, Joy, Sad, Disgust, Fear, Neutral`
- **Temporal Alignment & Feature-Level Fusion:**
  - Because CERT (15 fps) and Emotiv EPOC (9 rows/s) operated at different sampling rates, both streams were aggregated into **100 temporal subgroups per video per participant**, producing 100 synchronized rows per video per participant.
  - Unimodal feature sets (Emotiv-only, CERT-only) and the combined feature-level fused set (Emotiv & CERT) were evaluated independently.

---

## SVM Classification Pipeline

- **Classifier:** Support Vector Machine (Weka SMO — Sequential Minimal Optimization)
- **Validation:** 10-fold cross-validation (person-dependent, evaluated per participant and per video)
- **Temporal Windowing:** Evaluated on both the **full video** and the **last 30% of the video** to test whether affective responses peak toward the end of each clip.
- **Statistical Comparison:** Factorial repeated-measures ANOVA on F-measures (with Greenhouse–Geisser corrections where sphericity was violated).

---

## Key Quantitative Findings

### Mean Classification F-Measures (SD) by Modality and Temporal Window

| Affective State | Full Video: Emotiv (EEG) | Full Video: CERT (Face) | Full Video: Emotiv & CERT | Last 30%: Emotiv (EEG) | Last 30%: CERT (Face) | Last 30%: Emotiv & CERT |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Fear** | .055 (.181) | .294 (.357) | **.383 (.390)** | .186 (.357) | .431 (.444) | **.592 (.423)** |
| **Amusement** | .194 (.347) | .304 (.403) | **.503 (.418)** | .228 (.396) | .412 (.458) | **.550 (.478)** |
| **Disgust** | .056 (.185) | .272 (.385) | **.396 (.396)** | .174 (.345) | .473 (.437) | **.661 (.407)** |
| **Sadness** | .127 (.267) | .319 (.413) | **.445 (.437)** | .316 (.419) | .458 (.482) | **.572 (.482)** |
| **Neutral** | .140 (.288) | .441 (.392) | **.487 (.399)** | .380 (.421) | .569 (.425) | **.656 (.405)** |

### Main Conclusions

- **Multimodal Fusion Outperforms Unimodal Models:** Combining Emotiv EEG and CERT facial features yielded significantly higher F-measures than either modality alone, both across the full video ($F(1.10, 24.26) = 15.63, p < .001$; vs. Emotiv $r = .70$, vs. CERT $r = .80$) and in the last 30% of the video ($F(1.10, 24.26) = 16.30, p < .001$; vs. Emotiv $r = .76$, vs. CERT $r = .74$).
- **Facial Expressions Outperform Consumer-Grade EEG Alone:** CERT consistently outperformed Emotiv-only classification across all five affective states, while Emotiv EEG alone showed limited discrete emotion recognition performance (F-measures between .055 and .380).
- **Temporal Dynamics Matter:** Restricting classification to the final 30% of each clip significantly improved performance across all three setups — Emotiv ($F(1, 22) = 32.40, p < .001, r = .77$), CERT ($F(1, 22) = 7.26, p = .013, r = .50$), and Emotiv & CERT ($F(1, 22) = 11.51, p = .003, r = .59$) — supporting the hypothesis that elicited emotions intensify toward the end of video stimuli.

---

## Citation

```bibtex
@mastersthesis{deweert2017modality,
  author       = {de Weert, Svevo},
  title        = {Modality face off: Detecting affect by analyzing electroencephalography and facial expressions},
  school       = {Tilburg University, Faculty of Humanities},
  year         = {2017},
  month        = {December},
  type         = {Master's thesis},
  address      = {Tilburg, The Netherlands},
  url          = {https://arno.uvt.nl/show.cgi?fid=146673}
}
```
