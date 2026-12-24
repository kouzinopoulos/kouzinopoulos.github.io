---
layout: post
title: "Architecture Exploration and Compression of Neural Networks for Newtonian Noise Mitigation at the Einstein Telescope"
inline: false
related_posts: false
tags: ["2026", applied, GW]
---

<h3>Objective</h3>

Newtonian noise (NN), caused by the density fluctuations that seismic waves produce around the test masses, is expected to limit the low-frequency sensitivity of the Einstein Telescope (ET) [1]. Since it cannot be shielded, NN has to be estimated from an array of seismometers and subtracted. The standard approach is the Wiener filter, which is linear and optimal only for stationary noise. Previous work showed on simulated data that convolutional and graph neural networks perform similarly to the Wiener filter on stationary noise and clearly outperform it on single seismic events [2], while deep neural networks have also been applied to data from the Euregio Meuse-Rhine candidate site [3]. However, these models have not been evaluated in terms of computational cost or latency. The objective of this project is to explore neural network architectures for NN mitigation and to identify the best compression settings for them, quantifying the trade-off between mitigation performance and computational cost. 

<h3>How</h3>

You will use simulated seismometer data and the corresponding NN force on the mirror, generated with the simulation code [4] following the setup of [2]. Starting from the code of [2] and our ongoing replication, you will reproduce the Wiener filter and the convolutional network as baselines. You will then explore alternative architectures, such as smaller variants of the convolutional network or other models used for time-series regression, and compare them in terms of residual noise per frequency and event type, number of parameters and operations per sample. A key part of the project will focus on compressing the most promising models with pruning, using Torch-Pruning [5], and quantization, using hls4ml [6], and on finding the compression settings that give the best trade-off between mitigation performance and model size. If time permits, knowledge distillation can also be explored.

<h3>Outputs</h3>

Replication of the Wiener filter and convolutional baselines of [2]. Comparison of alternative neural network architectures and their compressed versions in terms of mitigation performance, model size and computational cost. A documented code repository and jupyter notebook extending the group's benchmark, and a recommendation of the best architecture and compression settings. If the validation yields state-of-the-art results and if time permits, the publication and presentation of the results in an international conference.

<h4>Prerequisites</h4>

<ol>
<li>Solid understanding of ML and DL fundamentals</li>
<li>High-level coding skills in Python</li>
<li>Nice to have or willing to learn: signal processing and compression techniques such as pruning and quantization</li>
</ol>

<ul>
<li>[1] Harms, J. (2019). Terrestrial gravity fluctuations. Living Reviews in Relativity. https://doi.org/10.1007/s41114-019-0022-2</li>
<li>[2] Kelleter, J., et al. (2026). NNNN: Neural Networks for Newtonian Noise Mitigation at the Einstein Telescope. arXiv:2606.19907. Code: https://gitlab.git.nrw/jan.kelleter/nnnn</li>
<li>[3] van Beveren, V., et al. (2023). A study of deep neural networks for Newtonian noise subtraction at Terziet in Limburg, the Euregio Meuse-Rhine candidate site for Einstein Telescope. Classical and Quantum Gravity. https://doi.org/10.1088/1361-6382/acf3c8</li>
<li>[4] Newtonian Noise Simulation: https://github.com/lc316353/Newtonian-Noise-Simulation</li>
<li>[5] Torch-Pruning: https://github.com/VainF/Torch-Pruning</li>
<li>[6] hls4ml: https://github.com/fastmachinelearning/hls4ml</li>
</ul>