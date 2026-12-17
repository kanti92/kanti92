## Hi, I am Carles 👋

I am a machine learning scientist with a PhD in deep learning and experience across research and industry. My work spans computer vision, generative modelling and computational science. I develop machine learning methods for large-scale, high-dimensional datasets, from designing neural network architectures and training objectives to building data pipelines, benchmarking models and developing open-source scientific software. Below you will find a selection of my projects, along with their source code, detailed documentation explaining how the methods work, and practical examples of how to use them.

**Projects**

- **Self-supervised inpainting of structured noise.** I developed [SpeckleNet](https://github.com/kanti92/SpeckleNet-core), a Python pipeline with which I trained and evaluated U-Nets, masked autoencoders and diffusion models in PyTorch to reconstruct structured noise in thousands of telescope image sequences with the aim to directly image exoplanets. The models adapt to each new sequence at test time. In preliminary tests on held-out observations, SpeckleNet reached deeper detection limits than standard methods. Presented at In the Spirit of Lyot 6 (Caltech, 2026, [video](https://www.youtube.com/watch?v=DTm-stt0hEs)) and On the shoulders of giants (Turin, 2026, [abstract](https://indico.ict.inaf.it/event/3326/contributions/25209/)).

- **Point-source detection in image sequences.** I developed [NA-SODINN](https://github.com/kanti92/NA-SODINN), a noise-adaptive ConvLSTM detector in PyTorch and TensorFlow/Keras for faint point sources in image sequences for the direct imaging of exoplanets. It ranked top two in on all three metrics of the [Exoplanet Imaging Data Challenge](https://exoplanet-imaging-challenge.github.io/), a benchmark of 12 methods currently used for detecting exoplanets ([A&A 2023](https://doi.org/10.1051/0004-6361/202346085)). I also applied NA-SODINN to a imaging survey of 150 stars, recovering the signatures of all the known exoplanets and flagged 13 new candidates  ([A&A 2026](https://doi.org/10.1051/0004-6361/202660463)).

- **Positive-unlabelled learning on a catalogue of Gaia space mission orbits.** [GaiaDR4-orbit-vetting](https://github.com/kanti92/GaiaDR4-orbit-vetting), developed within the Gaia DPAC consortium. Gaia Data Release 4 publishes hundreds of thousands of orbits fitted to the wobble of stars caused by unseen companions, a fraction of them spurious, with only a few hundred confirmed real orbits and a few tens of confirmed spurious ones as labels. I classify them with positive-unlabelled learning, bagging ensembles of gradient-boosted trees and random forests, validated on held-out labels of both classes, with calibrated probabilities and SHAP checks against the selection bias of the surveys. Code and method only, the data and results stay with the consortium.

- **Large scale data quality analysis.** [GaiaDR4-epoch-flags](https://github.com/kanti92/GaiaDR4-epoch-flags), data-quality analysis of the Gaia epoch astrometry, the stage before the orbit vetting. Which processing flags come with which gates, window classes and CCD columns, how many measurements of each star a flag whitelist keeps as a function of brightness, and which transits are recorded twice. pandas on tables of hundreds of millions of rows, with tests and CI.

- **Density-based clustering of young stellar groups.** [Clustering-GaiaDR2](https://github.com/kanti92/Clustering-GaiaDR2), a clean re-implementation of my 2018 work at the European Space Agency. Around each Herbig Ae/Be star it applies the Gaia DR2 astrometric quality cuts, clusters the stars in position, parallax and proper motion with DBSCAN, OPTICS and HDBSCAN, keeps the group that contains the host star and compares the members found by the three methods. The original analysis identified 166 new candidate members of these star-forming regions. scikit-learn and pandas, with tests and CI.


**Open-source contributions**

- **Vortex Image Processing (VIP).** I contributed to this [Python library for high-contrast imaging](https://github.com/vortex-exoplanet/VIP) by [implementing and testing `mask_roi`](https://github.com/vortex-exoplanet/VIP/pull/534), a function that selects reference pixels for noise modelling while excluding the region around a potential planet. I also co-authored the [2023 JOSS paper](https://doi.org/10.21105/joss.04774).

- **Exoplanet Imaging Data Challenge (EIDC).** I co-developed the [Phase 2 evaluation pipeline](https://github.com/exoplanet-imaging-challenge/phase2) that automatically scores and ranks submissions to this community benchmark for exoplanet detection. I built tools to [generate mock submissions](https://github.com/exoplanet-imaging-challenge/phase2/pull/1) and [visualise scores](https://github.com/exoplanet-imaging-challenge/phase2/pull/2), and enabled concurrent evaluations without file conflicts.

**Supervision, training and hackathons**

- EIDC toolkit, a Python package to download the challenge data and to submit, evaluate and rank algorithms, by [Elena Muolo](https://github.com/ellymuolo-gif) (master's project I supervised at the University of Geneva, 2026).

- AstroHackWeek 2022 (MPIA Heidelberg), VAEs and diffusion models to generate VLT/SPHERE frames, with [Omer Rochman](https://github.com/OmerRochman).

- Trained in deep learning and advanced machine learning with Gilles Louppe's [INFO8010](https://github.com/glouppe/info8010-deep-learning) and [INFO8004](https://github.com/glouppe/info8004-advanced-machine-learning) courses at ULiège during my PhD.

**Stack:** Python, PyTorch, TensorFlow/Keras, scikit-learn, Pandas, SQL, AWS, Git, Linux, Slurm.

[LinkedIn](https://www.linkedin.com/in/carlescantero) · [ORCID](https://orcid.org/0000-0003-2073-782X)
