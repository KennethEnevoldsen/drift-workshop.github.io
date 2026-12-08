---
layout: page
title: DRIFT
subtitle: Language Models in Nonstationary Environments
logo: /assets/images/drift-logo.svg
overview:
  - title: About
    url: "#workshop-description"
  - title: Call for papers
    url: "#cfp"
  - title: Invited speakers
    url: "#speakers"
  - title: Organisers
    url: "#organisers"
---

The first DRIFT workshop on Language Models in Nonstationary Environments will be held at the [26th NoDaLiDa Conference](https://eventsignup.ku.dk/nodalida-27) in Copenhagen. The workshop will take place in the morning session on Friday, May 28, 2027.

## Workshop description {#workshop-description}

Language models are no longer static artifacts. After release they are fine-tuned, merged, extended with memory and redeployed, while the language, knowledge and norms they are meant to reflect keep changing: new words enter use, meanings shift, facts expire, and what counts as acceptable behaviour is renegotiated. Yet our main tools for understanding and governing language models assume stability. Benchmarks are fixed snapshots that saturate and leak into training data. Alignment is treated as a target reached once and then preserved. Interpretability usually studies a single checkpoint rather than a model’s development.
This workshop starts from the premise that the model, the way we measure it, and the values we align it to are all moving targets, and that they need to be studied together. We invite work on three connected fronts:

* Learning over time: how models acquire, retain and forget knowledge and behaviours through continued training, editing and memory;
* Measuring over time: open-world evaluation, adaptive testing, living benchmarks, and monitoring under language and distribution drift;
* Aligning over time: iterative alignment as norms change, handling conflicting values, and keeping updated models corrigible.

We especially welcome work at the intersections, such as developmental interpretability that tracks how capabilities and alignment emerge over training, model diffing that characterises what changes between successive versions, or evaluations that remain valid as both models and targets shift. Smaller languages are a natural test case, with scarce data, frequent re-adaptation and few evaluation resources.
Topics of interest include, but are not limited to:

* Open-world evaluation of deployed models, e.g., Hofmann et al. (2025); Kapoor et al. (2026)
* Adaptive testing and living benchmarks
* Monitoring under language drift and distribution shift, e.g., Stengel-Eskin et al. (2026), Tonini et al. (2026)
* Iterative and continual alignment, e.g., Beltoft et al. (2026)
* Developmental interpretability, e.g., see position Biderman et al. (2026)
* Model diffing across fine-tuning, merging and updates, e.g., Minder et al. (2026)
* Continual learning, forgetting and memory in language models, e.g., survey: Yang et al. (2025)
* Continual development of language resources, e.g. Enevoldsen et al., (2026)
* Language change and its consequences for language models, especially in smaller languages

By bringing together researchers in continual learning, evaluation, alignment and language change, we aim to develop shared methods for language models that are continuously updated and need to accommodate challenging, non-stationary environments.

## Call for papers {#cfp}

*to be announced*

## Invited speakers {#speakers}

<div style="text-align: center; max-width: 220px;">
  <a href="https://anne-lauscher.de/">
    <img src="{{ site.baseurl }}/assets/images/annelauscher.jpg" alt="Anne Lauscher" style="width: 180px; height: 180px; border-radius: 50%; object-fit: cover; object-position: center 20%;">
  </a>
  <p style="margin: 0.5em 0 0;"><strong><a href="https://anne-lauscher.de/">Anne Lauscher</a></strong></p>
  <p style="margin: 0;">Full Professor, University of Hamburg</p>
</div>

*More invited speakers t.b.a.*

## Organisers {#organisers}

* Lukas Galke Poech, Associate Professor, University of Southern Denmark
* Kenneth Enevoldsen, Assistant Professor, Aarhus University
* Federico Torrielli, Postdoctoral Researcher, University of Southern Denmark
* Zafar Hussain, Postdoctoral Researcher, Aarhus University
* Andrea Blasi Nunez, Doctoral Researcher, University of Southern Denmark
* Gianluca Barmina, Doctoral Researcher, University of Southern Denmark
* Danial Namazifard, Doctoral Researcher, University of Southern Denmark

## References

Beltoft, S. L., Vistrup, J., Schneider-Kamp, P., & Poech, L. G. (2026). Living constitutions: Participatory alignment for sovereign foundation models. arXiv preprint arXiv:2611.13402.

Biderman, S., Khan, M.A., Mireshghallah, N., Arnett, C., Barez, F. and Saphra, N., 2026. Position: Don't Just" Fix it in Post": A Science of AI Must Study Training Dynamics. ICML 2026.

Hofmann, V., Heineman, D., Magnusson, I., Lo, K., Dodge, J., Sap, M., … & Smith, N. A. (2025). Fluid language model benchmarking. COLM 2025.

Kapoor, S., Kirgis, P., Schwartz, A., Rabanser, S., Allaire, J. J., Bommasani, R., … & Narayanan, A. (2026). Open-world evaluations for measuring frontier AI capabilities. arXiv preprint arXiv:2605.20520.

Minder, J., Dumas, C., Slocum, S., Casademunt, H., Holmes, C., West, R., & Nanda, N. (2026). Narrow finetuning leaves clearly readable traces in activation differences. ICLR.

Stengel-Eskin, E., Sander, N., Bonetti, C., Boguraev, S., Bowler, J., Sirin, H., & Kirby, S. (2026). GlossoGen: Emergent Language in Complex Multi-Agent LLM Interactions. arXiv preprint arXiv:2609.01491.

Tonini, F., Torrielli, F., Lautrup, A. D., Schneider-Kamp, P., Çelikok, M. M., & Poech, L. G. (2026). The Arbiter Agent: Continually Monitoring Multi-Agent Conversations to Detect Emergent Misalignment. AI Transparency Conference.

Yang, Y., Zhou, J., Ding, X., Huai, T., Liu, S., Chen, Q., … & He, L. (2025). Recent advances of foundation language models-based continual learning: A survey. ACM Computing Surveys, 57(5), 1-38.

Enevoldsen, K., Jensen, K. N., Kostkan, J., Szabó, B., Kardos, M., Vad, K., … & Nielbo, K. (2026). Dynaword: From One-shot to Continuously Developed Datasets. LREC 2026.
