<div align="center">
  <img src="assets/profile-banner-ridge.gif" width="100%" alt="Youngmin Seo — Machine learning research and engineering systems" />
  <p><strong>Machine Learning Research &nbsp;·&nbsp; Agent Systems &nbsp;·&nbsp; Computer Graphics</strong></p>
  <p>
    <a href="#research--publications">Research</a> &nbsp;·&nbsp;
    <a href="#agent-skills--selected-work">Agent Skills</a> &nbsp;·&nbsp;
    <a href="#systems--tooling">Systems</a> &nbsp;·&nbsp;
    <a href="#ongoing-explorations">Explorations</a>
  </p>
</div>

## About

I study machine learning models and build software systems around them. My work began with computer vision and neural-network architectures and has expanded into **agent workflows, 3D reconstruction, and tools for inspecting real outputs**.

One question connects these interests: **how can I verify that a system produced what it was intended to produce?** I try to make that question part of the workflow, from research experiments to software prototypes.

## Research & publications

<table>
  <tr>
    <td width="14%" valign="top"><strong>2026</strong><br/><sub>ACM TODAES</sub></td>
    <td valign="top">
      <strong><a href="https://doi.org/10.1145/3847672">WACA-UNet — Weakness-Aware Channel Attention for Static IR-drop Prediction</a></strong><br/>
      A computer-vision-based approach to estimating voltage-drop regions from heterogeneous chip-layout maps, with attention to underrepresented input features.<br/>
      <sub><a href="https://github.com/ictseoyoungmin/WACA-UNet">Source code</a> · <a href="https://arxiv.org/abs/2507.19197">Preprint</a></sub>
    </td>
  </tr>
  <tr>
    <td valign="top"><strong>2026</strong><br/><sub>IEEE Access</sub></td>
    <td valign="top">
      <strong><a href="https://doi.org/10.1109/ACCESS.2026.3667968">Swish-T — Enhancing Swish Activation with Tanh-Based Bias</a></strong><br/>
      An activation-function family exploring how bounded tanh-based bias changes learning behavior across network architectures.<br/>
      <sub><a href="https://github.com/ictseoyoungmin/Swish-T-pytorch">PyTorch implementation</a> · <a href="https://arxiv.org/abs/2407.01012">Preprint</a></sub>
    </td>
  </tr>
  <tr>
    <td valign="top"><strong>2023</strong><br/><sub>Applied Sciences</sub></td>
    <td valign="top">
      <strong><a href="https://doi.org/10.3390/app13052922">DRRU-Net — DCT-Coefficient-Learning RRU-Net for Image-Splicing Forgery Detection</a></strong><br/>
      An image-forensics model that combines learned visual features with JPEG compression artifacts in the DCT domain.<br/>
      <sub><a href="https://github.com/ictseoyoungmin/DRRU-Net">Source code</a> · <a href="https://doi.org/10.3390/app13052922">Paper</a></sub>
    </td>
  </tr>
</table>

<details>
  <summary><strong>View a research figure — Swish-T activation study</strong></summary>
  <p align="center">
    <a href="https://github.com/ictseoyoungmin/Swish-T-pytorch">
      <img src="https://raw.githubusercontent.com/ictseoyoungmin/Swish-T-pytorch/main/figs/plot_SiwshT_C.png" width="650" alt="Swish-T C activation-function plot from its source repository" />
    </a>
  </p>
</details>

## Agent Skills & selected work

I build tools that let agents construct, inspect, and revise actual artifacts — whether that's a line drawing, a 3D asset, or an interactive environment.

### img2drawing-live2d · Editable 2.5D character performance

<table>
  <tr>
    <td width="118" align="center" valign="middle"><a href="https://github.com/ictseoyoungmin/img2drawing-live2d"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing-live2d/main/assets/icon.svg" width="90" alt="img2drawing-live2d icon" /></a></td>
    <td valign="middle">
      <strong><a href="https://github.com/ictseoyoungmin/img2drawing-live2d">img2drawing-live2d ↗</a></strong><br/>
      Turn authored vector drawings into editable 2.5D characters. Inspect individual parts, adjust expression and motion guides, and play the result in an offline browser studio or embed it with the animation SDK.<br/>
      <sub><a href="https://ictseoyoungmin.github.io/img2drawing-live2d/?lang=en">Live gallery</a> · <a href="https://ictseoyoungmin.github.io/img2drawing-live2d/downloads/img2drawing-live2d.zip">Get the skill</a> · <a href="https://github.com/ictseoyoungmin/img2drawing-live2d/blob/main/ASSET-LICENSE.md">Example character license</a></sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><a href="https://ictseoyoungmin.github.io/img2drawing-live2d/?portrait=Solene&amp;lang=en"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing-live2d/main/docs/media/Solene-acting.gif" width="170" alt="Solene expression and movement preview" /></a><br/><sub><strong>Solene</strong> · <a href="https://ictseoyoungmin.github.io/img2drawing-live2d/media/Solene-replay.mp4">Drawing replay</a></sub></td>
    <td width="33%" align="center" valign="top"><a href="https://ictseoyoungmin.github.io/img2drawing-live2d/?portrait=Yura&amp;lang=en"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing-live2d/main/docs/media/Yura-acting.gif" width="170" alt="Yura expression and movement preview" /></a><br/><sub><strong>Yura</strong> · <a href="https://ictseoyoungmin.github.io/img2drawing-live2d/media/Yura-replay.mp4">Drawing replay</a></sub></td>
    <td width="33%" align="center" valign="top"><a href="https://ictseoyoungmin.github.io/img2drawing-live2d/?portrait=Rin&amp;lang=en"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing-live2d/main/docs/media/Rin-acting.gif" width="170" alt="Rin expression and movement preview" /></a><br/><sub><strong>Rin</strong> · <a href="https://ictseoyoungmin.github.io/img2drawing-live2d/media/Rin-replay.mp4">Drawing replay</a></sub></td>
  </tr>
</table>

### img2drawing · Explicit stroke authoring

<table>
  <tr>
    <td width="118" align="center" valign="middle">
      <a href="https://github.com/ictseoyoungmin/img2drawing">
        <img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing/main/skills/img2drawing/assets/icon.svg" width="90" alt="img2drawing official icon" />
      </a>
    </td>
    <td valign="middle">
      <strong><a href="https://github.com/ictseoyoungmin/img2drawing">img2drawing ↗</a></strong><br/>
      An agent drawing workflow based on <strong>explicit pencil strokes</strong> rather than one-shot image generation. Observation, authored strokes, rendering, and revision remain inspectable and replayable.<br/>
      <sub>Python · Stroke geometry · Rendering · Revision · Timelapse</sub><br/>
      <sub><a href="https://github.com/ictseoyoungmin/img2drawing/tree/main/showcase">Showcase and source examples</a></sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="https://github.com/ictseoyoungmin/img2drawing/tree/main/showcase/entries/croquis-sniper-girl-astra-v1"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing/main/showcase/entries/croquis-sniper-girl-astra-v1/timelapse.gif" width="210" alt="Character croquis pencil-stroke replay" /></a><br/><sub><strong>Character croquis</strong> · <a href="assets/drawing/featured-lineart.png">Finished line art</a></sub></td>
    <td width="50%" align="center" valign="top"><a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/media/portrait.gif"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing/main/docs/media/portrait.gif" width="210" alt="Graphite drawing replay of a woman with a blonde braid" /></a><br/><sub><strong>Graphite portrait</strong> · <a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/media/portrait.jpg">Reference</a></sub></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/media/steel.gif"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing/main/docs/media/steel.gif" width="210" alt="Drawing replay of cloth draped over a steel bowl" /></a><br/><sub><strong>Cloth and steel</strong> · <a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/media/steel.jpg">Reference</a></sub></td>
    <td width="50%" align="center" valign="top"><a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/media/gallery.gif"><img src="https://raw.githubusercontent.com/ictseoyoungmin/img2drawing/main/docs/media/gallery.gif" width="210" alt="Ink drawing replay of a sunlit gallery interior" /></a><br/><sub><strong>Sunlit gallery</strong> · <a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/media/gallery.jpg">Reference</a></sub></td>
  </tr>
</table>

<sub>Portrait, cloth and steel, and gallery are from the <a href="https://github.com/ictseoyoungmin/img2drawing/blob/main/docs/releases/v1.7.0.md">v1.7.0 drawing studies</a>.</sub>

### RefAs · Reference Asset Foundry

<table>
  <tr>
    <td width="118" align="center" valign="middle">
      <a href="https://github.com/ictseoyoungmin/refas">
        <img src="https://raw.githubusercontent.com/ictseoyoungmin/refas/main/skills/refas/assets/icon.svg" width="90" alt="RefAs official icon" />
      </a>
    </td>
    <td valign="middle">
      <strong><a href="https://github.com/ictseoyoungmin/refas">RefAs ↗</a></strong><br/>
      Vision-first 3D reconstruction tooling for observing references, building editable geometry, reviewing GLB renders, and revising individual parts through recorded evidence.<br/>
      <sub>3D reconstruction · GLB · Multiview comparison · Evidence</sub><br/>
      <sub><a href="https://github.com/ictseoyoungmin/refas/tree/main/examples/parameter-fit">Parameter-fit fixture</a> · <a href="https://github.com/ictseoyoungmin/refas/tree/main/examples/hard-surface">Hard-surface example</a></sub>
    </td>
  </tr>
</table>

### Immersive Web Simulation Forge

<table>
  <tr>
    <td width="118" align="center" valign="middle">
      <a href="https://github.com/ictseoyoungmin/immersive-web-simulation-forge">
        <img src="https://raw.githubusercontent.com/ictseoyoungmin/immersive-web-simulation-forge/main/skills/immersive-web-simulation-forge/assets/icon.svg" width="90" alt="Simulation Forge official icon" />
      </a>
    </td>
    <td valign="middle">
      <strong><a href="https://github.com/ictseoyoungmin/immersive-web-simulation-forge">Immersive Web Simulation Forge ↗</a></strong><br/>
      Reusable tools and examples for spatial web experiences and technical simulations, with functional state, deterministic capture, and explicit inspection.<br/>
      <sub>Three.js · WebGL · Simulation · Browser QA</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/ictseoyoungmin/immersive-web-simulation-forge/tree/main/examples/0.6.0/AEROLAB_X4_Drone_Wind_Tunnel">
        <img src="https://raw.githubusercontent.com/ictseoyoungmin/immersive-web-simulation-forge/main/examples/0.6.0/AEROLAB_X4_Drone_Wind_Tunnel/preview.webp" width="100%" alt="AEROLAB X4 drone wind tunnel preview from its public repository" />
      </a><br/>
      <sub><strong>AEROLAB X4</strong> · Wind-tunnel example</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/ictseoyoungmin/immersive-web-simulation-forge/tree/main/examples/0.7.0/realistic-ocean-simulation">
        <img src="https://raw.githubusercontent.com/ictseoyoungmin/immersive-web-simulation-forge/main/examples/0.7.0/realistic-ocean-simulation/preview.png" width="100%" alt="Ocean simulation from its public repository" />
      </a><br/>
      <sub><strong>Ocean</strong> · Real-time graphics example</sub>
    </td>
  </tr>
</table>

## Systems & tooling

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ictseoyoungmin/HADARA">
        <img src="https://raw.githubusercontent.com/ictseoyoungmin/HADARA/main/docs/assets/hadara_sub_right_name.png" width="270" alt="HADARA official project wordmark" />
      </a><br/>
      <strong><a href="https://github.com/ictseoyoungmin/HADARA">HADARA · Agent development evidence ↗</a></strong>
      <p>A local-first development workflow built around task capsules, inspectable evidence, current-state recovery, and guarded handoffs.</p>
      <sub>Node.js · CLI · Agent infrastructure</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ictseoyoungmin/talarion">Talarion ↗</a></h3>
      <strong>One game. Many runtimes.</strong>
      <p>An evolving portability and QA toolchain for games built for the web and Android, with replay, state comparisons, and target-specific checks.</p>
      <sub>JavaScript · Three.js · Godot · Android QA</sub>
      
    </td>
  </tr>
</table>

## Ongoing Explorations

Additional experiments in procedural 3D authoring and spatial interfaces.

### Procedural character & hair authoring

Strand-based hair geometry, layered guides, and interactive side-by-side comparisons for developing and inspecting character appearance.

<table>
  <tr>
    <td width="50%" align="center" valign="middle">
      <a href="assets/experiments/hair-side-by-side-full.png">
        <img src="assets/experiments/hair-side-by-side-full.png" width="400" alt="Side-by-side character hair comparison and controls" />
      </a><br/>
      <sub><strong>Hair appearance comparison</strong></sub>
    </td>
    <td width="50%" align="center" valign="middle">
      <a href="assets/experiments/hair-layer-guides-full.png">
        <img src="assets/experiments/hair-layer-guides-full.png" width="400" alt="Character hair guide layers, inspector and scene tree" />
      </a><br/>
      <sub><strong>Hair guide-layer inspection</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="middle">
      <a href="assets/experiments/refas-final-form.gif">
        <img src="assets/experiments/refas-final-form.gif" width="400" alt="RefAs-Character head and face viewed from different angles" />
      </a><br/>
      <sub><strong>07 · Final head and face review</strong></sub>
    </td>
    <td width="50%" align="center" valign="middle">
      <a href="assets/experiments/refas-pose-transitions.gif">
        <img src="assets/experiments/refas-pose-transitions.gif" width="400" alt="RefAs-Character moving between poses in the Korean national exercise routine" />
      </a><br/>
      <sub><strong>09 · National gymnastics pose transitions</strong></sub>
    </td>
  </tr>
</table>

### Interactive 3D creative environments

Exploring spatial interaction, multi-view inspection, and iterative review workflows for 3D work.

<table>
  <tr>
    <td width="50%" align="center" valign="middle">
      <a href="assets/experiments/spatial-3d-workspace.webp">
        <img src="assets/experiments/spatial-3d-workspace.webp" width="400" alt="Full view of a spatial 3D studio with a mechanical bird, multi-view panels and surrounding workspace" />
      </a><br/>
      <sub><strong>Spatial 3D workspace</strong></sub>
    </td>
    <td width="50%" align="center" valign="middle">
      <a href="assets/experiments/ym3d-dev-ing.png">
        <img src="assets/experiments/ym3d-dev-ing.png" width="400" alt="YM3D Studio showing a character portrait and hair editing controls" />
      </a><br/>
      <sub><strong>YM3D Studio · Work in progress</strong></sub>
    </td>
  </tr>
</table>

## Technology

<p>
  <img src="https://img.shields.io/badge/Python-243448?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-243448?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/JavaScript-243448?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-243448?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Three.js-243448?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Blender-243448?style=flat-square&logo=blender&logoColor=white" alt="Blender" />
  <img src="https://img.shields.io/badge/Git-243448?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

<sub>Computer vision · Machine learning · AI agents · 3D asset reconstruction · Rendering · Reproducible evaluation</sub>

---

<div align="center">
  <sub><strong>Build → Observe → Verify → Revise</strong></sub>
  <p><a href="https://github.com/ictseoyoungmin?tab=repositories">Explore public repositories ↗</a></p>
</div>
