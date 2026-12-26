---
title: Code & Tutorials · Hiro Taiyo Hamada
description: Analysis code, Python tools, simulations, and research resources published by Hiro Taiyo Hamada.
label: Code & Tutorial
heading: Code & tutorials
lead: Code and data accompanying papers, analysis tools, simulations, and summaries for researchers.
toc: true
---
## Serotonin regulation of brain-wide response (2024)

[[Hamada et al., Nat Commun, 2024](https://doi.org/10.1038/s41467-024-48489-6)] [[Preprint](https://doi.org/10.1101/2022.08.07.503074)] [[Tweets](https://twitter.com/HiroTHamadaJP/status/1556945435855446018)] [[Dataset](https://openneuro.org/datasets/ds005077)] [[Codes](https://github.com/Taiyou/OptofMRI_5HT)]

![Serotonin regulation of brain-wide response](code-serotonin.png)

## False Binocular Rivalry [Niikawa et al., Neurosci. Conscious., 2020]

With Dr. Miyahara, Dr. Niikawa, and Dr. Nishida. [[Niikawa et al., 2020](https://academic.oup.com/nc/article/2020/1/niaa018/5917596)] [[Original codes](https://github.com/Taiyou/FalseBinocularRivalryProject)]

![Demo of false binocular rivalry](code-binocular.gif)

## Tools for time series and gait data (2026)

Python tools for data that change over time, such as brain activity and walking.

<div class="services">
<div class="service"><h3>dmdkit</h3><p>Dynamic mode decomposition (DMD), which splits a multivariate time series into growing, decaying, and oscillating components. Forecasts are compared with simple baselines, and statistics come with significance tests.</p><p><a href="https://github.com/Taiyou/dmdkit" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>delay-embedding</h3><p>Delay embedding, which reconstructs the shape of a dynamical system from a time series. Handles multidimensional data and estimates the delay and dimension automatically.</p><p><a href="https://github.com/Taiyou/delay-embedding" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>gait-dynamics-features</h3><p>Extracts features from gait time series, including recurrence quantification analysis (RQA), stride variability, and step symmetry. The RQA is validated against PyRQA.</p><p><a href="https://github.com/Taiyou/gait-dynamics-features" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>gait-skeleton-visualization</h3><p>Turns gait marker data into 2D and 3D skeleton animations.</p><p><a href="https://github.com/Taiyou/gait-skeleton-visualization" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>gait_latent_dynamics</h3><p>Uses dimensionality reduction to study how gait relates to mental states such as anxiety and stress.</p><p><a href="https://github.com/Taiyou/gait_latent_dynamics" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>energy-landscape-analysis-demo</h3><p>A demo of energy landscape analysis, which finds stable combinations of symptoms, on simulated data for the K6 psychological distress scale.</p><p><a href="https://github.com/Taiyou/energy-landscape-analysis-demo" target="_blank" rel="noopener">Code</a></p></div>
</div>

![Example output from dmdkit. From left: eigenvalues, time course of each mode, and share of each regime over time](code-dmdkit.png)

The figure shows example output from dmdkit. From left: eigenvalues, the time course of each mode, and the share of each regime over time.

## Tools for language models and information (2026)

<div class="services">
<div class="service"><h3>Personality LLM Toolbox</h3><p>Estimates Big Five personality traits from open-ended text with large language models, with reliability analysis.</p><p><a href="https://github.com/Taiyou/personality-llm-toolbox" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>Epiplexity</h3><p>Estimates epiplexity, the amount of structure that an observer with limited computing power can learn from data. Implements the concept proposed by Finzi et al.</p><p><a href="https://arxiv.org/abs/2601.03220" target="_blank" rel="noopener">Paper</a> · <a href="https://github.com/Taiyou/Epiplexity" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>Mechanistic Interpretability Toolkit (in development)</h3><p>Tools for looking inside language models: activation extraction, attention analysis, linear probes, causal interventions, and sparse autoencoders.</p><p><a href="https://github.com/Taiyou/mecha-interp-toolbox-ongoing-" target="_blank" rel="noopener">Code</a></p></div>
</div>

## Simulations of science and society (2026)

<div class="services">
<div class="service"><h3>SciOps-sim</h3><p>Models research as a six-stage pipeline and simulates how optimization by AI changes its speed. A separate report revisits the assumptions using values from empirical studies.</p><p><a href="https://github.com/Taiyou/sciops-calibration-report" target="_blank" rel="noopener">Calibration report</a> · <a href="https://github.com/Taiyou/sciops-sim" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>ElectionSim</h3><p>An attempt to forecast all 465 seats in Japan’s 2026 House of Representatives election, using votes by 15 types of voter personas and analysis by several AI models.</p><p><a href="https://github.com/Taiyou/ElectionSim" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>YouTube data and the 2026 election</h3><p>Dashboards on the same election that combine YouTube, news, and polling data and compare seat forecasts from several models.</p><p><a href="https://github.com/Taiyou/youtube-election-analysis-2026" target="_blank" rel="noopener">Code</a></p></div>
</div>

## Websites and operations tools

<div class="services">
<div class="service"><h3>AI safety portal</h3><p>A Japanese-language starting point for learning about AI safety and joining the research. Covers papers, a glossary, introductory materials, fellowships, grants, and events, and updates automatically.</p><p><a href="https://taiyou.github.io/aisafety-portal/" target="_blank" rel="noopener">Site</a> · <a href="https://github.com/Taiyou/aisafety-portal" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>symbol-emergence hub</h3><p>A Japanese and English site collecting papers, labs, events, and videos on symbol emergence and collective predictive coding (CPC).</p><p><a href="https://symbol-emergence.net/" target="_blank" rel="noopener">Site</a> · <a href="https://github.com/Taiyou/symbol-emergence-hub" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>Winter birds of Tatsugo and birds of Amami</h3><p>A map, based on open data, of where in East Asia the birds that winter in Tatsugo, Amami Oshima, are recorded in summer (in Japanese).</p><p><a href="https://github.com/Taiyou/tatsugo-birds" target="_blank" rel="noopener">Code</a></p></div>
<div class="service"><h3>INTMAX Node Monitoring</h3><p>Monitors multiple INTMAX Block Builder nodes with Prometheus and Grafana.</p><p><a href="https://github.com/Taiyou/intmax-node-monitoring" target="_blank" rel="noopener">Japanese version</a> · <a href="https://github.com/Taiyou/intmax-node-monitoring-en" target="_blank" rel="noopener">Code</a></p></div>
</div>

## A summary of useful tools for transparent research on MRI (2020)

With Dr. Ryota Kanai. You can also check an example for sample size estimation with [a Jupyter notebook](https://github.com/Taiyou/SampleSizeEstimation). [[Tools for MRI Research](https://osf.io/w2y7q/)]

## Where to study neuroscience in Japan (2020)

This list was later developed by the Japan Neuroscience Society into a [directory of laboratories](https://www.jnss.org/laboratory_map.php).

[Spreadsheet: where to study neuroscience (undergraduate, graduate, and host institutions)](https://docs.google.com/spreadsheets/d/1tEHwlFVHHr52WvArlmw99gFYwqSgPK3iPmT4srWwbkE/edit?usp=sharing) (in Japanese)

## Notes on research about research (2020-)

[Research on research series on note](https://note.com/hirotaiyohamada/m/m41bf73ab295f) (in Japanese)
