## Hi, I'm Carles 👋

I'm an ML scientist with a PhD in deep learning. I build predictive models on large datasets, in research and in industry, and I mostly work on computer vision, generative modeling and time series. Lately that means dense prediction on image sequences, denoising and inpainting with diffusion models, vision transformers and U-Nets, and positive-unlabelled learning on millions of tabular records.

**Projects**

- [NA-SODINN](https://github.com/kanti92/NA-SODINN), my noise-adaptive ConvLSTM detector for point sources in image sequences, with calibrated F1-score decision thresholds and completeness curves, in TensorFlow/Keras and PyTorch, with a pytest suite and continuous integration on GitHub Actions. Trained to spot the faint image signature of a planet in telescope image sequences, it ranked top two in the [Exoplanet Imaging Data Challenge](https://exoplanet-imaging-challenge.github.io/) and, applied to a survey of 150 stars, it recovered the signatures of all the known companions and flagged 13 new exoplanet candidates ([A&A 2023](https://doi.org/10.1051/0004-6361/202346085), [A&A 2026](https://doi.org/10.1051/0004-6361/202660463)).
- **SpeckleNet**, a self-supervised image and video inpainting framework that I lead with an international team. Generative models (masked autoencoders, U-Nets, VAEs and diffusion models) learn the structured noise of thousands of telescope image sequences and reconstruct it behind masked regions, so that subtracting the prediction reveals signals buried in the noise, with per-sequence test-time training and a full evaluation pipeline on GPU clusters. Public release in preparation. The idea and the first results were presented in talks at two conferences, In the Spirit of Lyot 6 (Caltech, USA, February 2026, [video](https://www.youtube.com/watch?v=DTm-stt0hEs)) and On the shoulders of giants (Turin, Italy, March 2026, [abstract](https://indico.ict.inaf.it/event/3326/contributions/25209/)).
- [GaiaDR4-orbit-vetting](https://github.com/kanti92/GaiaDR4-orbit-vetting), machine-learning vetting of the astrometric orbital solutions of Gaia DR4, developed within the Gaia DPAC exoplanet pipeline. Positive-unlabelled bagging with anchored negatives and a calibrated orbit-reality score tell real companions from spurious fits, with leak-free held-out validation of both classes, SHAP checks against survey confounders, and UMAP / VAE exploration of the solution space. Code and method only, the data and results stay with the consortium.

**Open-source contributions**

- [VIP](https://github.com/vortex-exoplanet/VIP), the reference Python package for high-contrast imaging. Contributor to its development and tests, co-author of its [JOSS paper](https://doi.org/10.21105/joss.04774) (2023).
- [Exoplanet Imaging Data Challenge](https://exoplanet-imaging-challenge.github.io/), the community benchmark of post-processing algorithms. Co-built the automated evaluation and ranking of the submitted algorithms ([phase 2 package](https://github.com/exoplanet-imaging-challenge/phase2)).

**Supervision, training and hackathons**

- EIDC toolkit, a Python package to download the challenge data and to submit, evaluate and rank algorithms, by [Elena Muolo](https://github.com/ellymuolo-gif) (master's project I supervised at the University of Geneva, 2026).
- AstroHackWeek 2022 (MPIA Heidelberg), VAEs and diffusion models to generate VLT/SPHERE frames, with [Omer Rochman](https://github.com/OmerRochman).
- Trained in deep learning and advanced machine learning with Gilles Louppe's [INFO8010](https://github.com/glouppe/info8010-deep-learning) and [INFO8004](https://github.com/glouppe/info8004-advanced-machine-learning) courses at ULiège during my PhD.

**Stack:** Python, PyTorch, TensorFlow/Keras, scikit-learn, Pandas, SQL, AWS, Git, Linux, Slurm.

[LinkedIn](https://www.linkedin.com/in/carlescantero) · [ORCID](https://orcid.org/0000-0003-2073-782X)
