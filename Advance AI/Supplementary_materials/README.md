<img src="assets/banner.svg" width="100%" alt="Supplementary Materials. Advanced AI (AI5001), MS AI Semester 1, FAST Islamabad.">

Three research papers to read alongside the **Advanced AI (AI5001)** lectures at FAST NUCES Islamabad. They show where the course topics, such as intelligent agents, search and classification, appear in current research.

<p align="center">
<a href="#1-multimodal-agent-ai"><img src="assets/card-1.svg" width="272" alt="Paper 1: Multimodal Agent AI. Survey, 2025."></a>
<a href="#2-procedural-graphs"><img src="assets/card-2.svg" width="272" alt="Paper 2: Procedural Graphs. Preprint, 2026."></a>
<a href="#3-malware-detection-with-hybrid-deep-learning"><img src="assets/card-3.svg" width="272" alt="Paper 3: Malware Detection. Journal article, 2026."></a>
</p>

**Suggested order:** start with the survey for the big picture, then read Procedural Graphs for one specific agent method. The malware paper stands alone and fits best after the classification lecture.

---

## 1. Multimodal Agent AI

**Multimodal Agent AI: A Survey of Recent Advances and Future Directions**<br>
Sun et al., *Journal of Computer Science and Technology*, 40(4), 2025

<img src="assets/scene-multimodal-agent.svg" width="100%" alt="Text, image and audio flow into an agent that plans and decides, uses tools and models, and produces output, with feedback.">

A broad introduction to agents that work with language, vision and audio together.

<img src="assets/stats-1.svg" width="100%" alt="Six agent types, five levels of LLM agents, five application areas">

- **Foundations:** agent types from simple reflex to learning agents, and how agents evolved from rule-based systems to LLMs.
- **Core methods:** NLP, vision-language models (CLIP and Flamingo), reinforcement learning and multi-agent systems.
- **Applications:** healthcare, transportation, finance, software development and scientific research.
- **Open problems:** explainability, bias, privacy, scalability and robustness.

**Read with:** [Intelligent Agents slides](../Slides/Week_04_Intelligent_Agents.pptx), which cover the same agent types.

<a href="s11390-025-4802-8.pdf"><img src="assets/btn-pdf-1.svg" height="38" alt="Open the PDF"></a> <a href="https://doi.org/10.1007/s11390-025-4802-8"><img src="assets/btn-src-1.svg" height="38" alt="View on DOI"></a>

---

## 2. Procedural Graphs

**Procedural Graphs: Self-Evolving Execution Structures for LLM Agents**<br>
Lu, Chen, Wu and Arık, arXiv:2609.09153, 2026

<img src="assets/scene-procedural-graph.svg" width="100%" alt="A procedural graph with five steps. The active step lights up and shows guidance for what to do next.">

LLM agents can lose track of their goal on long tasks. This paper stores *what to do next* as a graph that guides the agent without forcing its choices.

<img src="assets/stats-2.svg" width="100%" alt="First or tied in 21 of 24 settings, seven baselines compared, four LLMs tested">

- **Key idea:** a knowledge graph stores facts. A Procedural Graph stores steps, and the conditions for moving between them.
- **Self-evolution:** an LLM compares failed and successful runs, then edits the graph. An edit is kept only if validation performance does not drop.
- **Result:** first or joint first in 21 of 24 model and benchmark combinations.
- **Trade-off:** the extra guidance increases token use, even when the agent needs fewer steps.

**Read with:** [Intelligent Agents slides](../Slides/Week_04_Intelligent_Agents.pptx) for goal-based and learning agents.

<a href="2609.09153v1.pdf"><img src="assets/btn-pdf-2.svg" height="38" alt="Open the PDF"></a> <a href="https://arxiv.org/abs/2609.09153"><img src="assets/btn-src-2.svg" height="38" alt="View on arXiv"></a>

---

## 3. Malware Detection with Hybrid Deep Learning

**Improving Malware Detection Performance Using Hybrid Deep Representation Learning with Heuristic Search Algorithms**<br>
Anuradha, Chouhan and Srinivas Rao, *Scientific Reports*, 2026

<img src="assets/scene-malware-detection.svg" width="100%" alt="Scaled app features pass through a CNN, a BiLSTM and self-attention, and the app is judged benign or malware.">

An applied deep learning paper that classifies Android apps as malware or benign.

<img src="assets/stats-3.svg" width="100%" alt="15,036 Android apps, 177 features used, 99.22% reported accuracy">

- **Model:** a CNN, a bidirectional LSTM and self-attention combined in one network.
- **Data:** 15,036 apps (5,560 malware and 9,476 benign), using 177 of 215 features.
- **Reported accuracy:** 99.22% on the main dataset, and 97.74% and 95.50% on two others.
- **Limits noted by the authors:** results may not generalize to new kinds of malware, and the model may be too heavy for small devices.

> [!NOTE]
> The file is named `Heuristic Search.pdf`, but this is mainly a deep learning paper. It says a heuristic method selects the features, yet gives little detail about it. To study heuristic search itself, use the [A* and heuristic search slides](../Slides/Week_03_with_Astar.pptx). This PDF is also an early, unedited version of the article.

**Read with:** [Classification slides](../Slides/Lec-07-Classification.pptx)

<a href="Heuristic%20Search.pdf"><img src="assets/btn-pdf-3.svg" height="38" alt="Open the PDF"></a> <a href="https://doi.org/10.1038/s41598-026-35481-x"><img src="assets/btn-src-3.svg" height="38" alt="View on DOI"></a>

---

## Questions to think about while reading

1. Which agent type from the lectures best describes an LLM agent guided by a Procedural Graph?
2. How is choosing the next step in a Procedural Graph similar to state-space search, and how is it different?
3. The malware dataset has more benign apps than malware. Which metrics matter besides accuracy?

<details>
<summary><b>Citations (BibTeX)</b></summary>

```bibtex
@article{sun2025multimodal,
  title   = {Multimodal Agent AI: A Survey of Recent Advances and Future Directions},
  author  = {Sun, Yu-Zhu and Sun, He-Li and Ma, Jian-Cong and Zhang, Peng and Huang, Xiao-Yong},
  journal = {Journal of Computer Science and Technology},
  volume  = {40},
  number  = {4},
  pages   = {1046--1063},
  year    = {2025},
  doi     = {10.1007/s11390-025-4802-8}
}

@misc{lu2026procedural,
  title         = {Procedural Graphs: Self-Evolving Execution Structures for LLM Agents},
  author        = {Lu, Yuxing and Chen, Yicheng and Wu, Shanchan and Ar{\i}k, Sercan {\"O}.},
  year          = {2026},
  eprint        = {2609.09153},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI}
}

@article{anuradha2026malware,
  title   = {Improving malware detection performance using hybrid deep representation learning with heuristic search algorithms},
  author  = {Anuradha, Anuradha and Chouhan, Arun Singh and Srinivas Rao, S.},
  journal = {Scientific Reports},
  year    = {2026},
  doi     = {10.1038/s41598-026-35481-x}
}
```

</details>

---

The papers belong to their authors and publishers and are shared here for study.

[Back to the semester overview](../../README.md)
