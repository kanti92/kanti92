## Hi, I am Carles 👋

I'm an ML scientist with a PhD in deep learning. I build predictive models on large datasets, in research and in industry, and I mostly work on computer vision, generative modeling and time series. Lately that means dense prediction on image sequences, denoising and inpainting with diffusion models, vision transformers and U-Nets, and positive-unlabelled learning on millions of tabular records.

The projects below are the ones whose code is public. Industry work and earlier projects, whose code belongs to the companies and institutions involved, are summarised further down and in my CV.

**Main projects**

- **Self-supervised inpainting of structured noise.** [SpeckleNet](https://github.com/kanti92/SpeckleNet-core) is a deep-learning framework in which U-Nets, masked autoencoders and diffusion models learn the structured noise of thousands of telescope image sequences by inpainting, so that a faint signal they cannot predict is left in the reconstruction error, with test-time training on every new sequence. On more than 30 held-out observations it outperforms the standard method of the field. Presented at In the Spirit of Lyot 6 (Caltech, 2026, [video](https://www.youtube.com/watch?v=DTm-stt0hEs)) and On the shoulders of giants (Turin, 2026, [abstract](https://indico.ict.inaf.it/event/3326/contributions/25209/)).

- **Point-source detection in image sequences.** [NA-SODINN](https://github.com/kanti92/NA-SODINN), my noise-adaptive ConvLSTM detector for point sources in image sequences, with calibrated F1-score decision thresholds and completeness curves, in TensorFlow/Keras and PyTorch, with a pytest suite and continuous integration on GitHub Actions. Trained to spot the faint image signature of a planet in telescope image sequences, it ranked top two in the [Exoplanet Imaging Data Challenge](https://exoplanet-imaging-challenge.github.io/) and, applied to a survey of 150 stars, it recovered the signatures of all the known companions and flagged 13 new exoplanet candidates ([A&A 2023](https://doi.org/10.1051/0004-6361/202346085), [A&A 2026](https://doi.org/10.1051/0004-6361/202660463)).

- **Positive-unlabelled learning on a catalogue of Gaia space mission orbits.** [GaiaDR4-orbit-vetting](https://github.com/kanti92/GaiaDR4-orbit-vetting), developed within the Gaia DPAC consortium. Gaia Data Release 4 publishes hundreds of thousands of orbits fitted to the wobble of stars caused by unseen companions, a fraction of them spurious, with only a few hundred confirmed real orbits and a few tens of confirmed spurious ones as labels. I classify them with positive-unlabelled learning, bagging ensembles of gradient-boosted trees and random forests, validated on held-out labels of both classes, with calibrated probabilities and SHAP checks against the selection bias of the surveys. Code and method only, the data and results stay with the consortium.

**Smaller projects**

- [GaiaDR4-epoch-flags](https://github.com/kanti92/GaiaDR4-epoch-flags), data-quality analysis of the Gaia epoch astrometry, the stage before the orbit vetting. Which processing flags come with which gates, window classes and CCD columns, how many measurements of each star a flag whitelist keeps as a function of brightness, and which transits are recorded twice. pandas on tables of hundreds of millions of rows, with tests and CI.

**Other machine-learning work (code not public)**

- **Data science in insurance** (RAONA, Barcelona, 2019). Fraud detection and cross-selling models (bagging and boosting) on millions of insurance records, trained and deployed on AWS. Clustering, variational autoencoders and NLP on ten years of customer call logs to categorise enquiries automatically.

- **Unsupervised learning at the European Space Agency** (Madrid, 2018). Density-based clustering of Gaia data to study star-forming regions, with 166 new candidate members (+50 % over previous catalogues).

**Open-source contributions**

- [VIP](https://github.com/vortex-exoplanet/VIP), the reference Python package for high-contrast imaging. Contributor to its development and tests, co-author of its [JOSS paper](https://doi.org/10.21105/joss.04774) (2023).

- [Exoplanet Imaging Data Challenge](https://exoplanet-imaging-challenge.github.io/), the community benchmark of post-processing algorithms. Co-built the automated evaluation and ranking of the submitted algorithms ([phase 2 package](https://github.com/exoplanet-imaging-challenge/phase2)).

**Supervision, training and hackathons**

- EIDC toolkit, a Python package to download the challenge data and to submit, evaluate and rank algorithms, by [Elena Muolo](https://github.com/ellymuolo-gif) (master's project I supervised at the University of Geneva, 2026).

- AstroHackWeek 2022 (MPIA Heidelberg), VAEs and diffusion models to generate VLT/SPHERE frames, with [Omer Rochman](https://github.com/OmerRochman).

- Trained in deep learning and advanced machine learning with Gilles Louppe's [INFO8010](https://github.com/glouppe/info8010-deep-learning) and [INFO8004](https://github.com/glouppe/info8004-advanced-machine-learning) courses at ULiège during my PhD.

**Stack:** Python, PyTorch, TensorFlow/Keras, scikit-learn, Pandas, SQL, AWS, Git, Linux, Slurm.

[LinkedIn](https://www.linkedin.com/in/carlescantero) · [ORCID](https://orcid.org/0000-0003-2073-782X)
