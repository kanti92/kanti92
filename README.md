## Hi, I am Carles 👋

I’m a machine learning scientist with a PhD in deep learning and experience across research and industry. My work spans computer vision, generative modelling and computational science. I develop machine learning methods for large-scale, high-dimensional datasets, from designing neural network architectures and training objectives to building data pipelines, benchmarking models and developing open-source scientific software. Below you’ll find a selection of my projects, along with their source code, detailed documentation explaining how the methods work, and practical examples of how to use them.

**Projects**

- **Self-supervised inpainting of structured noise.** I developed [SpeckleNet](https://github.com/kanti92/SpeckleNet-core), a Python pipeline with which I trained and evaluated U-Nets, masked autoencoders and diffusion models in PyTorch to reconstruct structured noise in thousands of telescope image sequences with the aim to directly image exoplanets. The models adapt to each new sequence at test time. In preliminary tests on held-out observations, SpeckleNet reached deeper detection limits than standard methods. Presented at In the Spirit of Lyot 6 (Caltech, 2026, [video](https://www.youtube.com/watch?v=DTm-stt0hEs)) and On the shoulders of giants (Turin, 2026, [abstract](https://indico.ict.inaf.it/event/3326/contributions/25209/)).

- **Point-source detection in image sequences.** I developed [NA-SODINN](https://github.com/kanti92/NA-SODINN), a noise-adaptive ConvLSTM detector in PyTorch and TensorFlow/Keras for faint point sources in image sequences for the direct imaging of exoplanets. It ranked top two in on all three metrics of the [Exoplanet Imaging Data Challenge](https://exoplanet-imaging-challenge.github.io/), a benchmark of 12 methods currently used for detecting exoplanets ([A&A 2023](https://doi.org/10.1051/0004-6361/202346085)). I also applied NA-SODINN to a imaging survey of 150 stars, recovering the signatures of all the known exoplanets and flagged 13 new candidates  ([A&A 2026](https://doi.org/10.1051/0004-6361/202660463)).

- **Positive-unlabelled learning on a catalogue of Gaia space mission orbits.** [GaiaDR4-orbit-vetting](https://github.com/kanti92/GaiaDR4-orbit-vetting), developed within the Gaia DPAC consortium. Gaia Data Release 4 publishes hundreds of thousands of orbits fitted to the wobble of stars caused by unseen companions, a fraction of them spurious, with only a few hundred confirmed real orbits and a few tens of confirmed spurious ones as labels. I classify them with positive-unlabelled learning, bagging ensembles of gradient-boosted trees and random forests, validated on held-out labels of both classes, with calibrated probabilities and SHAP checks against the selection bias of the surveys. Code and method only, the data and results stay with the consortium.

- **Large scale data quality analysis.** [GaiaDR4-epoch-flags](https://github.com/kanti92/GaiaDR4-epoch-flags), data-quality analysis of the Gaia epoch astrometry, the stage before the orbit vetting. Which processing flags come with which gates, window classes and CCD columns, how many measurements of each star a flag whitelist keeps as a function of brightness, and which transits are recorded twice. pandas on tables of hundreds of millions of rows, with tests and CI.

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
