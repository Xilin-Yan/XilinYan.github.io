---
title: "Markov chains and Bayesian inference"
collection: portfolio
order: 4
github: "https://github.com/Xilin-Yan/markov-chain-models"
paper: "https://github.com/Xilin-Yan/markov-chain-models/blob/main/docs/paper.pdf"
excerpt: "I tested a Metropolis sampler against an exact solution, then used simulated measurements to estimate a transfer rate between connected pools."
---

[Code on GitHub]({{ page.github }}) · [Technical paper (PDF)]({{ page.paper }}) · [Experiment report]({{ page.github }}/blob/main/docs/final-report.md)

## How accurate is the sampler?

I started with three independent time series. Each has a persistence coefficient that describes how much the present depends on the previous observation. The posterior distribution of each coefficient has an exact solution, so I could check the simulation against a known answer.

I reconstructed the MATLAB experiment in Python. In a seeded run with 900 retained Metropolis draws, all three sample means were within **0.003** of their exact posterior means.

[![Posterior histograms from 900 draws overlaid with three exact Gaussian density curves.]({{ '/assets/posterior.svg' | relative_url }})]({{ '/assets/posterior.svg' | relative_url }})

## Can we recover a transfer rate?

In a separate simulation, material flows between three pools along six directed paths. I fixed five rates and used noisy measurements of the pools to estimate the sixth. The posterior mean was **0.3016** for a simulated rate of **0.3000**, with a 95% credible interval of 0.2925 to 0.3115.

The [Python examples]({{ page.github }}/tree/main/python) also cover market shares, a single-server queue, and a bigram language model. The [MATLAB scripts]({{ page.github }}/tree/main/matlab) include the sampler, market forecasts, and queue simulation.
