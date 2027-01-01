<div align="center">

<h1>Lit from the Top:<br>Depth Foundation Models Overfit to Their Training Light</h1>

<p>
  <strong>OmniLit</strong> &nbsp;·&nbsp;
  Paper <em>(coming soon)</em> &nbsp;·&nbsp;
  Code <em>(upon acceptance)</em> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<img src="assets/teaser.png" width="100%" alt="Moving illumination to the bottom of the frame inverts depth predictions; OmniLit-FT and OmniLit-Align restore true relief polarity">

Left: relief medal under top vs. bottom calibrated lamp. Middle: Meteor Crater in north-up NAIP aerial imagery (bottom sun) and after 180° rotation (OmniLit-Align). Right: relief accuracy lost (pp) across all nine models on 26 objects when light moves from top to bottom.

</div>

## News

- **[2027-01]** The repository is online. Paper, training and alignment code, benchmark indices, evaluation scripts, and fine-tuned weights will be released upon acceptance.

## Introduction

Shading constrains surface relief only up to illumination direction: a bump lit from one side and a dent lit from the opposite side produce the same image. Evaluating nine monocular depth foundation models across cue-free renders, 26 photographed relief objects under calibrated lamps, and 17 shaded north-up aerial scenes reveals that all nine models resolve this ambiguity by overfitting to the top-lit statistics of upright training photographs—recovering relief accurately under top lighting and inverting it under bottom lighting. Controlled training experiments trace this preference causally to training illumination and show that single-light domain benchmarks fail to expose severe directional overfitting until test images rotate. We introduce **OmniLit**, a model-agnostic framework for removing this shortcut without degrading everyday depth estimation.

<p align="center"><img src="assets/overview.png" width="100%" alt="Overview of OmniLit: directional light overfitting finding, causal evidence, and OmniLit remedies"></p>

- **Diagnostic protocol & causal evidence.** An exact bump–dent symmetry bound ($b \le 2/\pi$) quantifies light-direction dependence across nine depth foundation models. Upright/inverted from-scratch training, single-side lamp selection without image rotation, and orbital fine-tuning demonstrate that training illumination sets the preferred light azimuth.
- **OmniLit-FT (light-balanced fine-tuning).** Fine-tuning on azimuth-balanced pairs with ordinary-scene self-distillation raises held-out relief object accuracy to **95.4–98.1%** ($b \le 0.01$), reduces orbital elevation RMSE by **32–43%**, preserves Depth Anything V2 accuracy on KITTI and NYUv2 (AbsRel within `0.003`), and achieves **19% lower RMSE** than the MCTED baseline using only **7%** of the training data.
- **OmniLit-Align & OmniLit-Check (training-free).** When illumination direction is known, rotating inputs toward each model's preferred azimuth improves all nine models on relief objects (up to **+32.3 pp** in the worst direction) and reduces 180°-rotated MCTED error from **152.9 m** to **55.6 m**. Shading-based self-verification (`OmniLit-Check`) further raises five zero-shot models to **87–93%** accuracy on HiRISE orbital terrain.

## Results

<p align="center"><img src="assets/gallery.png" width="100%" alt="Qualitative comparison on NYUv2 indoor scenes, held-out bottom-lit relief objects, and north-up aerial imagery"></p>

### OmniLit-FT: Light-Balanced Fine-Tuning

Held-out relief accuracy (%) across 26 photographed objects and 37 HiRISE orbital sites (four-fold cross-validation), alongside everyday scene depth retention (AbsRel ↓).

<div align="center">

<table>
<tr>
  <th rowspan="2">Model</th>
  <th colspan="2">Relief objects (26)</th>
  <th colspan="2">Orbital terrain (37)</th>
  <th>KITTI</th>
  <th>NYUv2</th>
</tr>
<tr>
  <th>Mean ↑</th><th>Worst ↑</th>
  <th>Mean ↑</th><th>Worst ↑</th>
  <th>AbsRel ↓</th><th>AbsRel ↓</th>
</tr>
<tr>
  <td>DA V2-S</td>
  <td align="center">73.0</td><td align="center">60.2</td>
  <td align="center">48.9</td><td align="center">19.8</td>
  <td align="center">0.084</td><td align="center">0.064</td>
</tr>
<tr>
  <td><strong>&nbsp;&nbsp;+ OmniLit-FT</strong></td>
  <td align="center"><strong>95.4</strong> (+22.4)</td><td align="center"><strong>94.9</strong> (+34.7)</td>
  <td align="center"><strong>82.6</strong> (+33.7)</td><td align="center"><strong>80.8</strong> (+61.0)</td>
  <td align="center">0.086</td><td align="center">0.065</td>
</tr>
<tr>
  <td>DA V2-B</td>
  <td align="center">76.3</td><td align="center">65.5</td>
  <td align="center">66.3</td><td align="center">62.0</td>
  <td align="center">0.082</td><td align="center">0.060</td>
</tr>
<tr>
  <td><strong>&nbsp;&nbsp;+ OmniLit-FT</strong></td>
  <td align="center"><strong>97.1</strong> (+20.8)</td><td align="center"><strong>96.5</strong> (+31.0)</td>
  <td align="center"><strong>86.7</strong> (+20.4)</td><td align="center"><strong>85.3</strong> (+23.3)</td>
  <td align="center">0.084</td><td align="center">0.061</td>
</tr>
<tr>
  <td>DA V2-L</td>
  <td align="center">76.8</td><td align="center">67.3</td>
  <td align="center">72.4</td><td align="center">63.7</td>
  <td align="center">0.078</td><td align="center">0.057</td>
</tr>
<tr>
  <td><strong>&nbsp;&nbsp;+ OmniLit-FT</strong></td>
  <td align="center"><strong>98.1</strong> (+21.3)</td><td align="center"><strong>97.9</strong> (+30.6)</td>
  <td align="center"><strong>88.1</strong> (+15.7)</td><td align="center"><strong>87.0</strong> (+23.3)</td>
  <td align="center">0.080</td><td align="center">0.058</td>
</tr>
<tr>
  <td>MoGe-2</td>
  <td align="center">75.4</td><td align="center">57.4</td>
  <td align="center">74.3</td><td align="center">66.1</td>
  <td align="center">0.056</td><td align="center">0.049</td>
</tr>
<tr>
  <td><strong>&nbsp;&nbsp;+ OmniLit-FT</strong></td>
  <td align="center"><strong>96.8</strong> (+21.4)</td><td align="center"><strong>95.6</strong> (+38.2)</td>
  <td align="center"><strong>87.5</strong> (+13.2)</td><td align="center"><strong>86.5</strong> (+20.4)</td>
  <td align="center">0.066</td><td align="center">0.052</td>
</tr>
</table>

</div>

### OmniLit-Align: Training-Free Input Alignment

Relief accuracy (%) as given versus under `OmniLit-Align` across all nine depth foundation models without modifying weights.

<div align="center">

<table>
<tr>
  <th rowspan="2">Model</th>
  <th colspan="2">Relief objects (26) · Mean ↑</th>
  <th colspan="2">Relief objects (26) · Worst ↑</th>
  <th colspan="2">NAIP aerial (17) · North-up ↑</th>
</tr>
<tr>
  <th>Given</th><th>OmniLit-Align</th>
  <th>Given</th><th>OmniLit-Align</th>
  <th>Given</th><th>OmniLit-Align</th>
</tr>
<tr><td>DA V2-S</td><td align="center">73.0</td><td align="center"><strong>85.5</strong> (+12.5)</td><td align="center">60.2</td><td align="center"><strong>84.7</strong> (+24.5)</td><td align="center">48.0</td><td align="center"><strong>75.3</strong> (+27.3)</td></tr>
<tr><td>DA V2-B</td><td align="center">76.3</td><td align="center"><strong>87.1</strong> (+10.8)</td><td align="center">65.5</td><td align="center"><strong>86.3</strong> (+20.8)</td><td align="center">59.8</td><td align="center"><strong>78.6</strong> (+18.8)</td></tr>
<tr><td>DA V2-L</td><td align="center">76.8</td><td align="center"><strong>85.5</strong> (+8.7)</td><td align="center">67.3</td><td align="center"><strong>84.3</strong> (+17.0)</td><td align="center">64.9</td><td align="center"><strong>74.5</strong> (+9.6)</td></tr>
<tr><td>DA3</td><td align="center">73.7</td><td align="center"><strong>84.1</strong> (+10.4)</td><td align="center">63.1</td><td align="center"><strong>82.8</strong> (+19.7)</td><td align="center">43.7</td><td align="center"><strong>83.3</strong> (+39.6)</td></tr>
<tr><td>MoGe-2</td><td align="center">75.4</td><td align="center"><strong>87.5</strong> (+12.1)</td><td align="center">57.4</td><td align="center"><strong>86.0</strong> (+28.6)</td><td align="center">76.8</td><td align="center"><strong>80.7</strong> (+3.9)</td></tr>
<tr><td>Depth Pro</td><td align="center">63.8</td><td align="center"><strong>74.1</strong> (+10.3)</td><td align="center">53.3</td><td align="center"><strong>73.5</strong> (+20.2)</td><td align="center">63.7</td><td align="center"><strong>66.8</strong> (+3.1)</td></tr>
<tr><td>Marigold</td><td align="center">73.1</td><td align="center"><strong>83.5</strong> (+10.4)</td><td align="center">57.8</td><td align="center"><strong>82.1</strong> (+24.3)</td><td align="center">50.2</td><td align="center"><strong>57.6</strong> (+7.4)</td></tr>
<tr><td>MiDaS</td><td align="center">68.5</td><td align="center"><strong>74.9</strong> (+6.4)</td><td align="center">62.1</td><td align="center"><strong>73.9</strong> (+11.8)</td><td align="center">42.7</td><td align="center"><strong>76.3</strong> (+33.6)</td></tr>
<tr><td>Lotus-D</td><td align="center">71.2</td><td align="center"><strong>86.8</strong> (+15.6)</td><td align="center">53.8</td><td align="center"><strong>86.1</strong> (+32.3)</td><td align="center">41.7</td><td align="center"><strong>57.4</strong> (+15.7)</td></tr>
</table>

</div>

### Single-Light Benchmark Blind Spot (MCTED)

Elevation RMSE (m ↓) on MCTED half-split validation patches (per-patch standardized). Single-light evaluation hides overfitting until test patches rotate by 180°.

<div align="center">

| Method | As distributed ↓ | Rotated 180° ↓ |
|:--|:-:|:-:|
| U-Net baseline (65k patches, flips) | 70.0 | 69.9 |
| DA V2-L, one-sided FT (4.4k patches) | **54.3** | 152.9 |
| **DA V2-L, one-sided FT + OmniLit-Align** | 55.6 | **55.6** (−97.3) |
| **DA V2-L, OmniLit-FT (4.4k patches)** | 56.2 | 55.4 |

</div>

## Citation

BibTeX will be added upon paper release.

## Acknowledgements

This work builds on public datasets and open-source depth foundation models including DiLiGenT-Π, NAIP / USGS 3DEP, HiRISE, MCTED, KITTI, NYUv2, Depth Anything V2/V3, MoGe-2, Depth Pro, Marigold, MiDaS, and Lotus.
