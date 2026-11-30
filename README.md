### Hi, I'm Ziqi Xu 👋

I'm a Ph.D. candidate in Computer Science at **Washington University in St. Louis**, advised by [Prof. Chenyang Lu](https://www.cse.wustl.edu/~lu/) in the [AI for Health Institute](https://aihealth.wustl.edu/). I build **reliable, deployable machine learning for clinical decision-making**, working closely with clinicians in anesthesiology, neurosurgery and public health.

**Research interests**

- **Trustworthy and uncertainty-aware ML.** Quantifying the uncertainty of each data source and of the final decision, for both classical models and large language models.
- **Multimodal AI for healthcare.** Fusing wearables, smartphone surveys (EMA), structured EHR and clinical notes.
- **EHR-based prediction and patient phenotyping.** Clinical risk prediction, clustering-based phenotypes and treatment decision support.

[🌐 Website](https://ziqixu-research.github.io) · [🎓 Google Scholar](https://scholar.google.com/citations?user=hRiMmwwAAAAJ) · [🆔 ORCID](https://orcid.org/0000-0003-4286-095X) · [💼 LinkedIn](https://www.linkedin.com/in/ziqixu000327)

---

#### 🧰 Code

> 🔒 My repositories contain **code and synthetic data only**. Study data are protected health information and are never included; each repo generates realistic synthetic data so every example runs end to end.

| Repository | Paper | What it does |
|---|---|---|
| [**uncertainty-aware-ppsp**](https://github.com/ziqixu-research/uncertainty-aware-ppsp) | IMWUT / UbiComp 2025 | Evidential multi-view fusion of smartphone EMA and clinical data. Each data source gets its own uncertainty, and sources are weighted per patient with Dempster's rule. Includes a pip-installable package, notebooks and synthetic data. Builds on [Trusted Multi-View Classification](https://openreview.net/forum?id=OOsR8BzCnl5) (Han et al., ICLR 2021; [GitHub](https://github.com/Han-Zongbo/TMC)). |
| [**m3tl-spine-surgery**](https://github.com/ziqixu-research/m3tl-spine-surgery) | IMWUT / UbiComp 2024 | M³TL: multi-modal multi-task learning from smartphone EMA, wearables and clinical data to predict pain, function and quality of recovery after spine surgery. Includes raw-data feature pipelines, EMA × wearable coupling features, multi-task sparse group lasso ([group-lasso](https://group-lasso.readthedocs.io)) and learnable task weights ([multi-task-learning-example](https://github.com/yaringal/multi-task-learning-example)). |
| [**mhealth-spine-recovery**](https://github.com/ziqixu-research/mhealth-spine-recovery) | Neurosurgery 2024 (1-month) & 2026 (12-month), **co-first author** | Pre-operative smartphone EMA and Fitbit data with a scikit-learn pipeline to predict 1- and 12-month recovery after lumbar spine surgery: EMA dynamics, wearable and EMA × Fitbit features, feature selection with confounder adjustment, and leave-one-out bootstrap evaluation. |
| [**chiari-phenotypes**](https://github.com/ziqixu-research/chiari-phenotypes) | Neurosurgery 2025, **co-first author** | Presenting phenotypes of Chiari-1 malformation with syringomyelia: site-based internal/external validation, Laplacian-score + clinician-survey feature selection, and K-modes clustering ([kmodes](https://github.com/nicodv/kmodes)) with stability analysis. |
| [**CURA**](https://github.com/sizhe04/CURA) (hosted by first author Sizhe Wang) | ACL 2026 (Main), **second author** | Clinical Uncertainty Risk Alignment for language-model risk prediction: fine-tunes a clinical LM on MIMIC-IV notes, then calibrates uncertainty with an individual term and a cohort-aware term that aligns predictions with neighbourhood risk in embedding space. |
| [**sts-select**](https://github.com/bcwarner/sts-select) (hosted by first author Benjamin C. Warner) | Findings of ACL 2025, **second author** | Feature selection for small clinical survey datasets that uses the semantic textual similarity between feature names and the target, from fine-tuned language models. On PyPI: `pip install sts-select`. |
| [**tVAE**](https://github.com/xuebing1234/tvae) (hosted by first author Bing Xue) | KDD 2023 (ADS), **third author** | Treatment VAE: disentangled latent representations for predicting treatment effects of scarcely available treatments (ECMO for COVID-19), validated on ISARIC and the public IHDP benchmark with standardised splits and metrics. |

#### 📄 Selected publications

<sub>\* equal contribution</sub>

- **Z. Xu**, J. Zhang, S. Haroutounian, et al., C. Lu. *Incorporating Uncertainty in Predictive Models Using Mobile Sensing and Clinical Data: A Case Study on Persistent Post-Surgical Pain.* **IMWUT / UbiComp 2025**. [[paper]](https://doi.org/10.1145/3729488) [[code]](https://github.com/ziqixu-research/uncertainty-aware-ppsp)
- **Z. Xu**, J. Zhang, J. K. Greenberg, et al., C. Lu. *Predicting Multi-dimensional Surgical Outcomes with Multi-modal Mobile Sensing: A Case Study with Patients Undergoing Lumbar Spine Surgery.* **IMWUT / UbiComp 2024**. [[paper]](https://doi.org/10.1145/3659628) [[code]](https://github.com/ziqixu-research/m3tl-spine-surgery)
- S. Wang, **Z. Xu**, C. Najjuuko, Y. Wu, C. Alba, C. Lu. *CURA: Clinical Uncertainty Risk Alignment for Language Model–Based Risk Prediction.* **ACL 2026** (Main). [[paper]](https://aclanthology.org/2026.acl-long.1567/) [[code]](https://github.com/sizhe04/CURA)
- B. C. Warner, **Z. Xu**, S. Haroutounian, T. Kannampallil, C. Lu. *Utilizing Semantic Textual Similarity for Clinical Survey Data Feature Selection.* **Findings of ACL 2025**. [[paper]](https://doi.org/10.18653/v1/2025.findings-acl.27) [[code]](https://github.com/bcwarner/sts-select)
- V. P. Gupta\*, **Z. Xu**\*, et al., C. Lu. *Using Artificial Intelligence to Identify Three Presenting Phenotypes of Chiari Type-1 Malformation and Syringomyelia.* **Neurosurgery 2025**. [[paper]](https://doi.org/10.1227/neu.0000000000003249) [[code]](https://github.com/ziqixu-research/chiari-phenotypes)
- S. Yakdan\*, **Z. Xu**\*, et al., J. K. Greenberg. *Real-Time Symptom and Wearable Monitoring May Improve Prediction of Postoperative Recovery in Lumbar Spine Surgery Beyond Standard Measures.* **Neurosurgery 2026**. [[paper]](https://doi.org/10.1227/neu.0000000000004195) [[code]](https://github.com/ziqixu-research/mhealth-spine-recovery)
- J. K. Greenberg\*, M. Frumkin\*, **Z. Xu**\*, et al., W. Z. Ray. *Preoperative Mobile Health Data Improve Predictions of Recovery From Lumbar Spine Surgery.* **Neurosurgery 2024**. [[paper]](https://doi.org/10.1227/neu.0000000000002911) [[code]](https://github.com/ziqixu-research/mhealth-spine-recovery)
- C. Najjuuko, **Z. Xu**, S. Kizito, C. Lu, F. M. Ssewamala. *Patterns of Maternal and Child Health Services Utilization and Associated Socioeconomic Disparities in Sub-Saharan Africa.* **Nature Communications 2025**. [[paper]](https://doi.org/10.1038/s41467-025-61350-8)
- B. Xue, A. S. Said, **Z. Xu**, et al., C. Lu. *Assisting Clinical Decisions for Scarcely Available Treatment via Disentangled Latent Representation.* **KDD 2023**. [[paper]](https://doi.org/10.1145/3580305.3599774) [[code]](https://github.com/xuebing1234/tvae)

Full list on my [website](https://ziqixu-research.github.io/publications/) and [Google Scholar](https://scholar.google.com/citations?user=hRiMmwwAAAAJ).

#### 🛠️ Tools I use

Python · PyTorch · scikit-learn · pandas · Hugging Face · R · SQL · Jupyter
