<img src="assets/banner.svg" width="100%" alt="Books and Reading. Advanced AI (AI5001), MS AI Semester 1, FAST Islamabad.">

The main textbook and one key article for the **Advanced AI (AI5001)** course at FAST NUCES Islamabad, with a guide to which pages go with each lecture.

<p align="center">
<a href="#1-artificial-intelligence-a-modern-approach"><img src="assets/card-textbook.svg" width="400" alt="Artificial Intelligence: A Modern Approach. Textbook, 3rd edition."></a>
<a href="#2-an-artificial-intelligence-life-cycle"><img src="assets/card-life-cycle.svg" width="400" alt="An AI Life Cycle. Research article, 2022."></a>
</p>

---

## 1. Artificial Intelligence: A Modern Approach

Stuart Russell and Peter Norvig, *3rd edition*, Pearson, 2010

<img src="assets/scene-textbook.svg" width="100%" alt="The seven parts of the textbook on a shelf. Each part lights up in turn and shows its title and chapters.">

The main reference for this course. The whole book is built around one idea: the **intelligent agent**, which observes its environment and acts on it.

<img src="assets/stats-textbook.svg" width="100%" alt="27 chapters, 7 parts, 1,151 PDF pages">

### Which pages to read for each lecture

| Topic | Slides | Read in the book | Page |
| :-- | :-- | :-- | :-: |
| Introduction to AI | [Lecture 1](../Slides/Lec-1-1-Introduction%20to%20AI.pdf) | 1. Introduction | 1 |
| Intelligent agents | [Week 4](../Slides/Week_04_Intelligent_Agents.pptx) | 2. Intelligent Agents | 34 |
| Problem solving | [Lecture 2-1](../Slides/Lec-2-1-Problem%20Solving.pptx.pdf) | 3. Solving Problems by Searching | 64 |
| Uninformed search: BFS, DFS, UCS, DLS, IDS | [Lecture 2-2](../Slides/Lec-2-2-Uninformed%20Search%20%28DFS%20and%20BFS%29.pptx.pdf), [Lecture 3](../Slides/Lec-3-Uninformed%20Search%20%28UCS-%20DLS-%20IDS-%20BS%29%20-Autosaved-.pptx.pdf) | 3.4 Uninformed Search Strategies | 81 |
| Informed search: greedy and A* | [Lecture 4](../Slides/Lec-4-Informed%20Search-Local%20Search%20Algorithm.pptx.pdf) | 3.5 Informed (Heuristic) Search Strategies | 92 |
| Minimax and alpha-beta pruning | [Lecture 5](../Slides/Lec-05-Adversarial%20Search%2C%20CPS%20.pdf) | 5. Adversarial Search | 161 |
| Constraint satisfaction | [Examples](../Slides/CPS%20examples.pdf) | 6. Constraint Satisfaction Problems | 202 |
| Linear regression | [Lecture 6](../Slides/Lec-06-Linear%20Regression.pptx) | 18.6 Regression and Classification with Linear Models | 717 |
| Decision trees | [Lecture 7](../Slides/Lec-07-Classification.pptx) | 18.3 Learning Decision Trees | 697 |
| K-nearest neighbors | [Lecture 8](../Slides/Lec-8-%20KNN.pptx) | 18.8 Nonparametric Models | 737 |
| Support vector machines | [Lecture 8](../Slides/Lec-8-SVM.pptx) | 18.9 Support Vector Machines | 744 |

> [!TIP]
> Page numbers are the ones printed in the 3rd edition. In a PDF viewer, **add 19** to reach the right page. For example, printed page 81 is PDF page 100.

> [!NOTE]
> The clustering lectures ([K-means and more](../Slides/Lec-8-Un-Supervised%20Learning%20%28Clustering%29-.pptx), [DBSCAN](../Slides/Lec-9-Un-Supervised%20Learning%20%28DBSCAN%20Clustering%29-%20-%20Copy.pptx)) go beyond this book. Section 20.3 (page 816) covers clustering with mixtures of Gaussians, so use the slides for the rest.

A newer 4th edition is available, but its chapter and page numbers differ from the ones above. The official Python code also follows the 4th edition.

<a href="https://aima.cs.berkeley.edu/"><img src="assets/btn-website.svg" height="38" alt="Official website"></a> <a href="https://github.com/aimacode/aima-python"><img src="assets/btn-code.svg" height="38" alt="Python code"></a>

---

## 2. An Artificial Intelligence Life Cycle

**An artificial intelligence life cycle: From conception to production**<br>
Daswin De Silva and Damminda Alahakoon, *Patterns*, 3(6), 2022

<img src="assets/scene-life-cycle.svg" width="100%" alt="The AI life cycle in three phases, design, develop and deploy, each with its own role. A stale model starts a new cycle.">

The textbook explains how AI methods work. This article explains how to run a real AI project, from the first idea to a system people use.

<img src="assets/stats-life-cycle.svg" width="100%" alt="3 phases, 19 stages, 14 pages">

- **Before you start:** assess the risks, including privacy, security, trust and social impact.
- **Three roles:** a data scientist designs, an ML scientist develops and an ML engineer deploys.
- **Beyond accuracy:** ethics, explainability and monitoring are stages of their own.
- **After release:** *model drift* means accuracy falls as the data changes, so retrain. A *stale* model no longer fits the problem, so rethink it.

**Read with:** [AI Life Cycle slides](../Slides/AI_Lifecycle_Lecture.pptx), which are based on this article.

<a href="1-s2.0-S2666389922000745-main.pdf"><img src="assets/btn-read.svg" height="38" alt="Open the PDF"></a> <a href="https://doi.org/10.1016/j.patter.2022.100489"><img src="assets/btn-doi.svg" height="38" alt="View DOI"></a>

---

## How to study with these

1. **Before the lecture:** read the matching section once, without stopping at every detail.
2. **After the lecture:** trace each algorithm by hand on a small example, then run it in Python.
3. **Before the exam:** try the exercises at the end of the chapter.
4. **For your project:** use the 19 stages as a checklist.

<details>
<summary><b>Citations (BibTeX)</b></summary>

```bibtex
@book{russell2010artificial,
  title     = {Artificial Intelligence: A Modern Approach},
  author    = {Russell, Stuart J. and Norvig, Peter},
  edition   = {3},
  publisher = {Pearson},
  year      = {2010},
  isbn      = {978-0-13-604259-4}
}

@article{desilva2022lifecycle,
  title   = {An artificial intelligence life cycle: From conception to production},
  author  = {De Silva, Daswin and Alahakoon, Damminda},
  journal = {Patterns},
  volume  = {3},
  number  = {6},
  pages   = {100489},
  year    = {2022},
  doi     = {10.1016/j.patter.2022.100489}
}
```

</details>

---

The textbook is copyrighted by Pearson Education. The life cycle article is open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Supplementary materials](../Supplementary_materials/README.md) · [Semester overview](../../README.md)
