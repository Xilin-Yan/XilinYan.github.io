---
title: "Adaptive infrared scanning for methane leaks"
collection: portfolio
order: 1
excerpt: "BEST Lab, UC Berkeley · How should an infrared sensor choose its next measurement, and how should we score its first alarm?"
---

**[BEST Lab](https://best.berkeley.edu/), UC Berkeley**  
Undergraduate Research Assistant, Machine Learning Team (URAP) · Aug 2026–Present

An infrared sensor can only observe part of a scene at a time. Each reading changes what we know about a possible leak and where it makes sense to look next.

## Estimating the source

I implemented a Bayesian estimator that uses sparse simulated infrared measurements to infer where methane is escaping and how quickly. I also tested how an incorrect assumption about the emission rate changes the reconstructed gas plume.

## Comparing scanning strategies

I built a closed-loop benchmark to compare how different policies choose the next scan. A raster scan follows a fixed pattern. A Bayesian search uses earlier measurements to guide the sensor. I also evaluated two policies trained with proximal policy optimization (PPO), a reinforcement learning algorithm.

To measure both detection and false alarms, I compared strategies across 192 simulated episodes, pairing each leak scenario with a no-leak control.

## What counts as a detection?

Suppose a sensor points to the wrong area on its first alarm and finds the leak on its third. One scoring rule counts that as a detection. A stricter rule looks only at the strongest region flagged on the first alarm.

I replayed the same logs under four scoring rules to separate the effects of repeated alarms and multiple reported regions. I also varied the background, sensor noise, visual distractions, and wind speed in controlled simulations to isolate sources of false alarms.
