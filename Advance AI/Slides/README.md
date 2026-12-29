<img src="assets/banner.svg" width="100%" alt="Lecture Slides. Advanced AI (AI5001), MS AI Semester 1, FAST Islamabad.">

All lecture slides for **Advanced AI (AI5001)** at FAST NUCES Islamabad, grouped by topic. Some topics have more than one deck, because the slides come from different lectures and semesters. The first deck in each table is a good place to start.

<img src="assets/roadmap.svg" width="100%" alt="Course roadmap in seven stops: foundations, search, evolution, games and CSPs, supervised learning, clustering, and System 1 AI.">

| | Topic | Main ideas | Read in the book |
| :-: | :-- | :-- | :-- |
| 1 | [Foundations](#1-foundations) | What AI is, intelligent agents, the AI life cycle | Chapters 1 and 2 |
| 2 | [Search](#2-search) | BFS, DFS, UCS, A\*, hill climbing | Chapters 3 and 4 |
| 3 | [Evolutionary methods](#3-evolutionary-methods) | Genetic algorithms, swarms, simulated annealing | Section 4.1 |
| 4 | [Games and constraints](#4-games-and-constraints) | Minimax, alpha-beta pruning, CSPs | Chapters 5 and 6 |
| 5 | [Supervised learning](#5-supervised-learning) | Regression, decision trees, KNN, SVM | Chapter 18 |
| 6 | [Clustering](#6-clustering) | K-means, hierarchical clustering, DBSCAN | Section 20.3 |
| 7 | [System 1 AI](#7-system-1-ai) | Fast decision models compared with LLMs | Not covered |

Exact page numbers are in the [Books guide](../Books/README.md).

---

## 1. Foundations

<img src="assets/scene-agent.svg" width="100%" alt="An intelligent agent senses its environment, decides what to do and acts on it, in a loop.">

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [What is AI?](Lec-1-1-Introduction%20to%20AI.pdf) | Four ways to define AI, its history and where it is used | 44 |
| [AI fields and project steps](Intro%20to%20AI%20%26%20AI%20Life%20Cycle.pptx) | A tour of AI fields, then the steps of an AI project from problem to evaluation | 37 |
| [Rational agents](Lec-1-2-Introduction%20to%20AI%20.pdf) | Weak AI, rationality, PEAS, types of environment and agent | 44 |
| [Intelligent agents in detail](Week_04_Intelligent_Agents.pptx) | The vacuum world, more PEAS examples and the main agent types | 28 |
| [The 19-stage AI life cycle](AI_Lifecycle_Lecture.pptx) | Design, develop and deploy, and who does what | 12 |

---

## 2. Search

<img src="assets/scene-search.svg" width="100%" alt="The same tree explored two ways. Breadth-first visits one level at a time, depth-first follows one branch at a time.">

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [Problem solving](Lec-2-1-Problem%20Solving.pptx.pdf) | Turning a real problem into states, actions and a goal | 30 |
| [BFS, DFS and uniform cost](Lec-2-2-Uninformed%20Search%20%28DFS%20and%20BFS%29.pptx.pdf) | Step-by-step traces, and time and memory costs | 70 |
| [Depth-limited, iterative deepening and bidirectional](Lec-3-Uninformed%20Search%20%28UCS-%20DLS-%20IDS-%20BS%29%20-Autosaved-.pptx.pdf) | Fixing the weak points of DFS, with a comparison of all methods | 32 |
| [Greedy, A\* and hill climbing](Lec-4-Informed%20Search-Local%20Search%20Algorithm.pptx.pdf) | Using a heuristic, an 8-puzzle example and local search | 51 |
| [A\* worked example](Week_03_with_Astar.pptx) | A full A\* run on one graph, node by node | 32 |
| [Uninformed search with the Romania map](Examples-uninformed.pdf) | The classic examples, with many small steps | 65 |
| [BFS and DFS summary](Week_04_with_uninformed.pptx) | A short recap | 8 |
| [Depth-limited and uniform cost summary](Week_05_2.pptx) | Three depth-limited examples, plus uses and limits | 14 |

**Practice:** [Quiz 2 and Quiz 3](../Quiz%20and%20Assignments/README.md#1-quizzes-and-practice)

---

## 3. Evolutionary methods

<img src="assets/scene-evolution.svg" width="100%" alt="Genetic algorithm: two parent bit strings are cut and swapped to make two children, then one bit mutates.">

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [Genetic algorithms](L7-GeneticAlgorithm-11112022-114012am%20%281%29.pptx) | Encoding, selection, crossover and mutation, with three solved examples | 43 |
| [Self-modifying algorithms](Lec-10-Self%20Modifying%20Algos.ppt) | Hill climbing, simulated annealing, ant colony, particle swarm, differential evolution and co-evolution | 55 |

**Practice:** [Roulette wheel questions](../Quiz%20and%20Assignments/README.md#1-quizzes-and-practice)

---

## 4. Games and constraints

<img src="assets/scene-games.svg" width="100%" alt="A minimax tree with alpha-beta pruning. The second branch returns 3, which cannot beat 5, so its other two leaves are skipped.">

**Games**

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [Minimax, alpha-beta and an introduction to CSPs](Lec-05-Adversarial%20Search%2C%20CPS%20.pdf) | Both algorithms step by step, then the parts of a CSP | 47 |
| [Adversarial search](L8-AdversialSearch-17112022-020325pm-02052023-105734am.pptx) | Types of games, the tic-tac-toe tree and pruning | 26 |
| [Alpha-beta example 1](AB%20pruning%20Ex1.pdf) | One tree, solved one step per page | 36 |
| [Alpha-beta example 2](AB%20pruning%20Ex2.pdf) | A second tree to test yourself on | 42 |

**Constraint satisfaction problems (CSPs)**

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [CSPs in depth](csps1.ppt) | Map coloring, exam scheduling, backtracking and which variable to choose first | 37 |
| [CSP examples](CPS%20examples.pdf) | Forward checking, arc consistency and tree-structured problems | 7 |

**Practice:** [Smart home problem](../Quiz%20and%20Assignments/README.md#1-quizzes-and-practice)

---

## 5. Supervised learning

<img src="assets/scene-supervised.svg" width="100%" alt="Gradient descent moves a line step by step until it fits the data points and the error stops shrinking.">

**Machine learning basics**

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [Introduction to machine learning](Lec-06-Intro%20to%20Machine%20Learning.pdf) | AI, ML and deep learning compared, and the types of learning. Also as [PowerPoint](Lec-06-Intro%20to%20Machine%20Learning.pptx) | 53 |
| [Machine learning workflow](Lecture%20%23%201-2%20Machine%20Learning%20Basics.pptx) | Parameters, hyperparameters, and training, validation and test data | 54 |
| [Linear regression](Lec-06-Linear%20Regression.pptx) | Cost function and gradient descent | 56 |

**Decision trees**

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [Classification and information gain](Lec-07-Classification.pptx) | Building a tree by hand, then pruning it | 22 |
| [Decision trees, part 1](Lecture%20%23%208-1%20Decision%20Trees.pptx) | Choosing the best split using classification error | 48 |
| [Decision trees, part 2](Lecture%20%23%208-2%20Decision%20Trees.pptx) | When to stop growing the tree, and other ways to split | 30 |

**KNN and SVM**

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [K-nearest neighbors](Lec-8-%20KNN.pptx) | Distance functions, choosing K and cross-validation | 36 |
| [KNN solved examples](L10--KNN-12122022-120331pm.pptx) | Worked examples, plus the confusion matrix and its metrics | 39 |
| [Support vector machines](Lec-8-SVM.pptx) | Maximum margin, soft margin, kernels and Python code | 44 |

**Practice:** [Quiz 1 and Assignment 2](../Quiz%20and%20Assignments/README.md)

---

## 6. Clustering

<img src="assets/scene-clustering.svg" width="100%" alt="K-means: points join their nearest centre, the centres move to the middle of their points, and the groups settle.">

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [K-means](Lec-8-Un-Supervised%20Learning%20%28Clustering%29-.pptx) | The algorithm, choosing K, checking quality and where it fails | 59 |
| [Hierarchical clustering and DBSCAN](Lec-9-Un-Supervised%20Learning%20%28DBSCAN%20Clustering%29-%20-%20Copy.pptx) | Single, complete and average linkage, then density-based clusters | 36 |
| [Cluster analysis recap](Clustering.ppt) | K-means and hierarchical clustering side by side, with class activities | 23 |
| [Agglomerative clustering, solved](Agglomerative_Clustering_Solution.pdf) | Every merge step and the dendrograms, for single and complete linkage | 5 |

**Further reading:** [Semi-Supervised Learning With Deep Embedded Clustering](https://doi.org/10.1109/ACCESS.2019.2891970) (IEEE Access, 2019) combines a few labelled images with many unlabelled ones.

**Practice:** [Quiz 1 and Assignment 2](../Quiz%20and%20Assignments/README.md)

---

## 7. System 1 AI

<img src="assets/scene-system-1.svg" width="100%" alt="A question goes to Jev for a fast decision with a confidence, or to an LLM for a slower written answer.">

| Slides | What you will learn | Pages |
| :-- | :-- | :-: |
| [Jev compared with LLMs](Week%2007_Jev_vs_LLM.pptx) | When a fast decision model is enough, when you need an LLM, and how to combine them | 21 |

> [!NOTE]
> Jev was released in September 2026, so this topic is changing quickly. The slides warn that the speed and cost claims come from the company that makes it.

---

## How to use these slides

1. **Follow the numbers.** Each topic builds on the ones before it.
2. **Start with the first deck** in each table, then use the others for more examples.
3. **Pause at worked examples** and solve the next step yourself before moving on.
4. **Finish with the practice link** to check what you remember.

> [!TIP]
> Some file names say "CPS". They mean **CSP**, constraint satisfaction problem.

The slides belong to their authors and are shared here for study.

[Books](../Books/README.md) · [Quiz and assignments](../Quiz%20and%20Assignments/README.md) · [Supplementary materials](../Supplementary_materials/README.md) · [Semester overview](../../README.md)
