---
title: "CPG: Channel Pruning with DFS Guided Grouping for Efficient Medical Image Segmentation"
collection: publications
category: conferences
permalink: /publication/cpg-medical-image-segmentation
excerpt: "We used depth-first search to identify channels that can be pruned together in medical image segmentation networks."
date: 2024-01-01
venue: "International Conference on Neural Information Processing (ICONIP)"
authors: "Xilin Yan, Fuyan Zhang, Yuqi Li, Zhen Qiu, Boyuan Zhao, Jiarui Li, Hansheng Zeng, Yihao Chen, and Chuanguang Yang"
conference: "ICONIP 2024"
doi: "10.1007/978-981-96-6585-3_20"
codeurl: "https://github.com/Xilin-Yan/ICONIP2024"
---

{{ page.authors | replace: "Xilin Yan", "**Xilin Yan**" }}

In a U-Net, a channel in one layer can feed several downstream layers through skip connections. Removing channels independently can break those connections.

I developed a method that uses depth-first search to group dependent channels and prune them together. I evaluated it on U-Net and U-Net++ for skin lesion segmentation on the ISIC dataset.

[Publisher’s page](https://doi.org/{{ page.doi }}) · [Code]({{ page.codeurl }})
