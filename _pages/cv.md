---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

[Download CV (PDF)]({{ '/files/Xilin_Yan_CV.pdf' | relative_url }}) · [Email](mailto:{{ site.author.email }}) · [Google Scholar]({{ site.author.googlescholar }})

## Education

**University of California, Berkeley** · Expected Dec 2027  
B.A. in Applied Mathematics and B.A. in Data Science  
Cumulative GPA 3.84/4.00 · Dean’s Honors List

**Research interests** · Multimodal learning, vision-language models, computer vision  
**Selected coursework** · Machine Learning, Data Structures, Databases, Probability, Numerical Analysis

## Research experience

**[BEST Lab, UC Berkeley](https://best.berkeley.edu/)**  
*Undergraduate Research Assistant (URAP), Machine Learning Team* · Aug 2026–Present

- Implemented a Bayesian estimator of methane leak location and emission rate from sparse infrared readings in simulation. Tested how errors in the assumed emission rate affect plume reconstruction.
- Built a closed-loop benchmark for adaptive scanning. Compared detection and false alarms across 192 simulated episodes, pairing each leak scenario with a no-leak control.
- Rescored the same runs under four rules to test how repeated alarms and multiple reported regions affect policy rankings. Isolated sources of false alarms in controlled simulations.

**[Advanced Computational Medicine Laboratory, UNC–Chapel Hill](https://www.acmlab.org/)**  
*Research Assistant* · May 2026–Present

- Co-developed four workflows for Alzheimer’s research covering PET-to-MRI registration and SUVR mapping, fMRI signal projection onto the cortex, FreeSurfer reconstruction, and cortical thickness mapping at each surface vertex.
- Improved the desktop interface for Wanda, an AI assistant for neuroimaging. Added preloading for skill and file browsers, fixed worker readiness checks, wrote regression tests, and surfaced formatting errors.

**Institute of Computing Technology, Chinese Academy of Sciences**  
*Research Assistant, Scientific Machine Learning* · Feb 2024–Jan 2026

- Developed a depth-first search method for pruning groups of channels in U-Net and U-Net++. Reduced computation by 30% while maintaining 95% accuracy on the ISIC dataset.
- Co-developed MM-NO, which uses cross-modal attention to combine dense fields encoded by a Fourier neural operator with sparse sensor readings encoded by a Transformer.
- Evaluated MM-NO on Navier–Stokes and shallow-water equations. On the 2D Navier–Stokes benchmark, it reduced relative error by about 28% compared with a unimodal Fourier neural operator.

**Biomechanics Laboratory, San José State University**  
*Research Assistant, Biomechanics* · Jun 2024–Sep 2024

- Compared mechanical work and power in traditional and advanced running shoes using SPSS. Modeled force transfer in COMSOL to study lower-limb loading, energy return, and running efficiency.

## Selected publications

{% for paper in site.publications reversed %}
**[{{ paper.title }}](https://doi.org/{{ paper.doi }})**  
{{ paper.authors | replace: "Xilin Yan", "**Xilin Yan**" }}. *{{ paper.conference }}*.
{% endfor %}

## Research training

**Department of Applied Mathematics, Brown University**  
*Learner and Researcher* · Dec 2023–Feb 2024

- Built graphical models in RStudio and studied probability in optimization, including gamma-normal transformations and convergence of random variables.
- Simulated a three-pool model in MATLAB using Markov chain Monte Carlo for my final report.

## Industry experience

**Shanghai Pudong Development Bank**  
*Data Systems Intern* · Jul 2025–Aug 2025

- Translated manual procedures for dormant accounts, guarantee appointments, collateral registration, and account risk checks into software requirements.
- Documented requirements for UnionPay risk reports, MySQL storage, Java and Spring services, web service APIs, authentication, and notifications.

**China Everbright Bank, Chongqing Branch**  
*Investment Banking Intern, Medical Group* · Jul 2024–Aug 2024

- Used Black–Scholes pricing, Monte Carlo simulation, and value at risk to assess pricing and downside risk for medical device companies.
- Prepared investment reports and presented an analysis of China’s healthcare sector and centralized procurement policies.

## Selected project

**[Predictive Modeling for Portfolio Recommendation](https://github.com/Xilin-Yan/stock-portfolio-selection)**

- Combined 2017 Compustat fundamentals with 2018 stock prices, transforming 33,269 records into a dataset of 4,305 companies and 2,714 variables.
- Filtered incomplete and constant variables, imputed missing values, and used principal component analysis to reduce dimensionality.
- Compared classification and regression models with five-fold cross-validation. Selected a boosted regression model by portfolio profit to propose a 12-stock allocation for a simulated $1 million portfolio.

## Honors and awards

Kaggle Silver Medal · NeurIPS 2024 – Predict New Medicines with BELKA · 89th of 1,946 teams

## Technical skills

- **Languages** · Python, Java, SQL, R, MATLAB, Scheme
- **Machine learning** · PyTorch, computer vision, model compression, neural operators, Transformers
- **Math and data** · PDE modeling, optimization, probability, statistical modeling, PCA, cross-validation
- **Tools** · GitHub, COMSOL, SPSS, RStudio

## Software copyrights

- Computer File Encryption System
- Computer Firewall Optimization System
- Applied Mathematics Knowledge Management Software V1.0
