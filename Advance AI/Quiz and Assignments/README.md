<img src="assets/banner.svg" width="100%" alt="Quiz and Assignments. Advanced AI (AI5001), MS AI Semester 1, FAST Islamabad.">

Quizzes, practice problems, assignments and the course project for **Advanced AI (AI5001)** at FAST NUCES Islamabad.

<p align="center">
<a href="#1-quizzes-and-practice"><img src="assets/card-quizzes.svg" width="400" alt="Quizzes and practice: search, clustering, KNN, CSP and GA."></a>
<a href="#2-assignment-1-path-planning"><img src="assets/card-assignment-1.svg" width="400" alt="Assignment 1: path planning, a research paper re-implemented."></a>
<a href="#3-assignment-2-app-usage-patterns"><img src="assets/card-assignment-2.svg" width="400" alt="Assignment 2: app usage patterns, own dataset with KNN and clustering."></a>
<a href="#4-course-project-news-summarization"><img src="assets/card-project.svg" width="400" alt="Course project: news summaries with fewer made-up facts."></a>
</p>

---

## 1. Quizzes and practice

<img src="assets/scene-search.svg" width="100%" alt="Depth-first search exploring a tree from the start node S until it reaches the goal G.">

| File | What it covers | Solution | Review first |
| :-- | :-- | :-: | :-- |
| [Quiz 1](Quiz1_Solutions.pdf) | Z-score scaling, one K-means iteration, KNN with k = 3 and k = 5 | Yes | [KNN](../Slides/Lec-8-%20KNN.pptx), [clustering](../Slides/Lec-8-Un-Supervised%20Learning%20%28Clustering%29-.pptx) |
| [Quiz 2](Quiz%202.docx) | Depth-first and depth-limited search on a tree (two versions) | No | [Lecture 2-2](../Slides/Lec-2-2-Uninformed%20Search%20%28DFS%20and%20BFS%29.pptx.pdf), [Lecture 3](../Slides/Lec-3-Uninformed%20Search%20%28UCS-%20DLS-%20IDS-%20BS%29%20-Autosaved-.pptx.pdf) |
| [Quiz 3](Quiz%203.docx) | A* search on a weighted graph, and what happens when a heuristic value or edge changes (two versions) | No | [Lecture 4](../Slides/Lec-4-Informed%20Search-Local%20Search%20Algorithm.pptx.pdf) |
| [Smart home problem](Smart_Home_CSP_Solution.pdf) | Constraint satisfaction: 7 devices, 4 modes and 14 rules, solved with arc consistency, backtracking and forward checking | Yes | [Lecture 5](../Slides/Lec-05-Adversarial%20Search%2C%20CPS%20.pdf), [CSP examples](../Slides/CPS%20examples.pdf) |
| [Roulette wheel practice](Roulette_Wheel_GA_Questions.pdf) | Genetic algorithms: 9 questions, from easy to hard, with an answer key | Yes | The method reminder on page 1 |

> [!TIP]
> Try each question on paper before you open the solution. Quizzes 2 and 3 each have two versions, so solve one with your notes and the other without.

---

## 2. Assignment 1: Path planning

**Task:** choose a research paper with no public code, rebuild its method from scratch, and compare the results. [Read the brief](Assignment%201.pdf)

**Paper chosen:** *An Adaptive A\* Algorithm for Mobile Robots Global Path Planning*, Electronics, 2026

<img src="assets/scene-path-planning.svg" width="100%" alt="A-star search explores a grid with obstacles and then draws the path from start to goal.">

The paper improves A\* search for robots with three ideas: a heuristic weight that changes with distance, a distance measure that mixes Euclidean and Manhattan, and a clean-up step that removes unnecessary points from the path.

<img src="assets/stats-assignment-1.svg" width="100%" alt="3 ideas re-built, 3 maps re-drawn, paths 4.12 m shorter on average">

| Claim in the paper | Reproduced? | What happened |
| :-- | :-: | :-- |
| Shorter paths | Yes | 4.12 m shorter on average, compared with 2.66 m in the paper |
| Fewer sharp corners | Yes | A larger reduction than the paper reports |
| Faster planning | No | The new method searched 2 to 6 times more nodes, so it was slower |

The paper's maps were only available as pictures, so they were re-drawn cell by cell and checked against the paper's own baseline. The speed result is reported as an open question, not as proof that the paper is wrong.

**Files:** [Source code](adaptive_astar_code.zip) (Python) · [IEEE-format report](Assignment1_IEEE_Report.pdf)

---

## 3. Assignment 2: App usage patterns

**Task:** build your own dataset, explore it, then apply KNN, K-means and agglomerative clustering. [Read the brief](Assignment%202%20Advanced%20AI.pdf)

**Question:** can you tell whether an app is for social use, entertainment or productivity from *how* it is used, without knowing its name?

<img src="assets/scene-app-usage.svg" width="100%" alt="Scatter plot of 102 real app usage records. Social, Entertainment and Productivity apps form partly separate groups.">

<sub>The real dataset: six usage features per record, reduced to two dimensions with PCA.</sub>

<img src="assets/stats-assignment-2.svg" width="100%" alt="102 records collected, 8 anonymous users, 88.5% KNN test accuracy">

- **Data:** daily screen time, opens and notifications for six apps.
- **KNN:** 23 of 26 unseen records classified correctly with K = 1.
- **Clustering:** K-means and Ward linkage found clear groups, but they follow *how* people use apps (heavy chatting, long scrolling, quick checks) more than the official category.
- **Lesson:** adding a weekday or weekend feature made the results worse, so it was left out.

> [!IMPORTANT]
> The dataset is small, and the same people appear in both the training and test data. Expect lower accuracy for someone new.

**Files:** [Notebook](Assignment2_App_Usage.ipynb) · [Report](Assignment2_Final_Report.pdf) · [Dataset](App_Usage_Dataset.xlsx) · [Extracted features](extracted_features.csv)

---

## 4. Course project: News summarization

**Goal:** summarize news articles without inventing facts, a common problem known as *hallucination*.

<img src="assets/scene-summarization.svg" width="100%" alt="Five steps: pick key sentences, clean idioms and names, write the summary, check the facts, output. If a made-up fact is found, the summary is written again.">

- **Phase 1:** a literature review comparing ten recent papers and the gaps they leave.
- **Proposed method:** TextRank picks the key sentences, then BART, PEGASUS and T5 models write the summary.
- **Fact checking:** FactCC, QA-Eval and BERTScore test the result. If it fails, the summary is written again with stricter limits.

**Files:** [Literature review](Phase1_Literature_Review.pdf) · [Method diagram](Summarization_Method.pdf)

---

## Use this work fairly

These files are here to help you learn. Use them to check your understanding, not to submit as your own. The Assignment 1 brief treats copied work as plagiarism.

[Books](../Books/README.md) · [Slides](../Slides) · [Supplementary materials](../Supplementary_materials/README.md) · [Semester overview](../../README.md)
