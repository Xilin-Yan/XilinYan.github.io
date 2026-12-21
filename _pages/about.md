---
permalink: /
title: "Xilin Yan"
author_profile: true
excerpt: "UC Berkeley undergraduate studying multimodal learning and computer vision, with research on adaptive methane sensing and neuroimaging."
redirect_from:
  - /about/
  - /about.html
---

I’m an undergraduate at **UC Berkeley** double majoring in **Applied Mathematics** and **Data Science**. I expect to graduate in December 2027. My research interests include multimodal learning, vision-language models, and computer vision.

[CV (PDF)]({{ '/files/Xilin_Yan_CV.pdf' | relative_url }}) · [Google Scholar]({{ site.author.googlescholar }}) · [GitHub](https://github.com/Xilin-Yan) · [Email](mailto:{{ site.author.email }})

## Current research

**[Adaptive methane sensing]({{ '/portfolio/methane-sensing/' | relative_url }}) · BEST Lab, UC Berkeley**

Where should an infrared sensor look next to find a methane leak? I built a simulation benchmark to compare fixed scans, Bayesian search, and reinforcement learning policies. I study how their rankings change when only the first alarm counts.

**[Neuroimaging with Wanda]({{ '/portfolio/wanda/' | relative_url }}) · ACM Lab, UNC–Chapel Hill**

I co-developed four workflows for Alzheimer’s research to align PET and MRI scans, map brain activity, and measure cortical thickness. I also work on the desktop interface for Wanda, the lab’s AI assistant for neuroimaging.

## Earlier research

From February 2024 to January 2026, I worked at the [Institute of Computing Technology, Chinese Academy of Sciences]({{ '/portfolio/portfolio-1/' | relative_url }}). My work there led to two papers on multimodal modeling and efficient computer vision.

- **[MM-NO]({{ '/publication/mm-no' | relative_url }})** · IEEE ICASSP 2026  
  Predicting physical dynamics from dense fields and sparse sensor readings.
- **[CPG]({{ '/publication/cpg-medical-image-segmentation' | relative_url }})** · ICONIP 2024 · First author · [Code](https://github.com/Xilin-Yan/ICONIP2024)  
  Pruning groups of channels in medical image segmentation networks.

## Selected projects

{% assign projects = site.portfolio | where_exp: "project", "project.github" | sort: "order" %}
{% for project in projects %}
**[{{ project.title }}]({{ project.url | relative_url }})** · [GitHub]({{ project.github }}){% if project.paper %} · [Technical paper]({{ project.paper }}){% elsif project.demo %} · [Try the demo]({{ project.demo | relative_url }}){% elsif project.analysis %} · [Analysis]({{ project.analysis }}){% endif %}<br>
{{ project.excerpt | strip_html | strip }}
{% endfor %}
