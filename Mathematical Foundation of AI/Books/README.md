<img src="assets/banner.svg" width="100%" alt="Books and Lecture Notes. Mathematical Foundations of AI, MS AI Semester 1, FAST Islamabad.">

Three books and one set of lecture notes for **Mathematical Foundations of AI (AI5002)** at FAST NUCES Islamabad, with a guide to what to read for each topic.

<img src="assets/stats-books.svg" width="100%" alt="4 books and notes, 2,012 pages, 8 course topics covered">

<p align="center">
<a href="#1-introduction-to-applied-linear-algebra"><img src="assets/card-vmls.svg" width="400" alt="Applied Linear Algebra, Boyd and Vandenberghe, 2018."></a>
<a href="#2-convex-optimization"><img src="assets/card-cvx.svg" width="400" alt="Convex Optimization, Boyd and Vandenberghe, 2004."></a>
<a href="#3-mathematical-foundations-of-machine-learning"><img src="assets/card-kim.svg" width="400" alt="Foundations of Machine Learning, lecture notes by Seongjai Kim."></a>
<a href="#4-introduction-to-machine-learning-with-python"><img src="assets/card-python.svg" width="400" alt="Machine Learning with Python, Müller and Guido, 2016."></a>
</p>

---

## What to read for each topic

You don't need to read all 2,012 pages. Find your topic and open only those chapters.

| | Topic | Applied Linear Algebra | Convex Optimization | Foundations of ML | ML with Python |
| :-: | :-- | :-- | :-- | :-- | :-- |
| 1 | [Data, PCA and LDA](../Slides/README.md#1-data-and-dimensions) | – | – | 6 (p. 141), 7 (p. 157) | 3 (p. 131), 4 (p. 211) |
| 2 | [Regression and regularization](../Slides/README.md#2-regression-and-regularization) | 12 (p. 225), 13 (p. 245), 15.4 (p. 325) | 6.3 (p. 305) | – | 2, linear models (p. 45) |
| 3 | [Logistic regression](../Slides/README.md#3-logistic-regression) | – | 7.1 (p. 351) | 5.1 (p. 99), 5.2 (p. 103) | 2 (p. 56), 5 (p. 275) |
| 4 | [Convexity and optimality](../Slides/README.md#4-optimization-foundations) | C.2 (p. 447) | 2 (p. 21), 3 (p. 67), 4 (p. 127) | – | – |
| 5 | [Gradient descent, Newton, constraints](../Slides/README.md#5-optimization-methods) | C.3 (p. 448) | 5 (p. 215), 9 (p. 457), 10 (p. 521) | 4 (p. 63) | – |
| 6 | [Neural networks](../Slides/README.md#6-neural-networks) | – | – | 3 (p. 43), 9 (p. 269) | 2, neural networks (p. 104) |
| 7 | [Probability and statistics](../Slides/README.md#7-probability-and-statistics) | – | 7 (p. 351) | – | – |
| 8 | [Clustering](../Slides/README.md#8-clustering) | 4 (p. 69) | – | 8 (p. 207) | 3, clustering (p. 168) |

> [!TIP]
> These are the page numbers printed in the books. In a PDF viewer, **add 10** for *Applied Linear Algebra* and *Foundations of ML*, and **add 14** for the other two.

> [!NOTE]
> None of these books teaches basic probability. For topic 7, start with the [probability notes](../Slides/README.md#7-probability-and-statistics) and use *Convex Optimization* only for maximum likelihood.

---

## 1. Introduction to Applied Linear Algebra

**Vectors, Matrices, and Least Squares**<br>
Stephen Boyd and Lieven Vandenberghe, Cambridge University Press, 2018

<img src="assets/scene-least-squares.svg" width="100%" alt="Least squares: the line moves until the total area of the squared errors is as small as possible.">

The friendliest place to start. It builds everything from vectors and needs very little background.

- **Best chapters for this course:** 12 (least squares), 13 (data fitting) and 15 (regularization).
- **Nice extra:** chapter 4 teaches K-means using only distances.
- **Start here if** matrix notation in the slides feels hard. Chapters 1, 3 and 6 will fix that.

<a href="vmls.pdf"><img src="assets/btn-vmls.svg" height="38" alt="Open the PDF"></a> <a href="https://web.stanford.edu/~boyd/vmls/"><img src="assets/btn-vmls-web.svg" height="38" alt="Official website"></a>

---

## 2. Convex Optimization

Stephen Boyd and Lieven Vandenberghe, Cambridge University Press, 2004

<img src="assets/scene-convex-set.svg" width="100%" alt="A set is convex if the line between any two of its points stays inside. The first shape passes the test, the second does not.">

The standard reference on the subject. It explains *why* some problems are safe to solve: when a problem is convex, any local minimum is also the best answer overall.

- **Best chapters for this course:** 2 to 4 (sets, functions, problems) and 9 (gradient descent and Newton's method).
- **Harder but useful:** chapter 5, on Lagrange multipliers and the KKT conditions.
- **Reading tip:** this is a graduate text. Look at the pictures and examples first, and skip the proofs the first time.

<a href="bv_cvxbook.pdf"><img src="assets/btn-cvx.svg" height="38" alt="Open the PDF"></a> <a href="https://web.stanford.edu/~boyd/cvxbook/"><img src="assets/btn-cvx-web.svg" height="38" alt="Official website"></a>

---

## 3. Mathematical Foundations of Machine Learning

Lecture notes by Seongjai Kim, Mississippi State University, version of February 2024

<img src="assets/scene-chapters.svg" width="100%" alt="The 11 chapters of the lecture notes on a shelf. Each one lights up in turn and shows its title.">

It covers five of the eight topics and mixes the maths with short Python programs.

- **Best chapters for this course:** 4 (optimization), 7 (PCA and LDA), 8 (clustering) and 9 (neural networks).
- **Good for practice:** most chapters end with exercises, and there is a set of projects at the back.

<a href="Mississipie_lecture_notes.pdf"><img src="assets/btn-kim.svg" height="38" alt="Open the PDF"></a> <a href="https://www.youtube.com/@mathtalent"><img src="assets/btn-kim-web.svg" height="38" alt="Video lectures"></a>

---

## 4. Introduction to Machine Learning with Python

Andreas C. Müller and Sarah Guido, O'Reilly Media, 2016

<img src="assets/scene-python.svg" width="100%" alt="Two lines of code: fit the model on known flowers, then predict the name of a new one. The answer is setosa.">

Hardly any maths, a lot of code. Read it next to the others to see each method working with scikit-learn.

- **Best chapters for this course:** 2 (linear models and neural networks), 3 (PCA and K-means) and 5 (measuring results).
- **Watch out:** it was written for an older version of scikit-learn, so a few commands have changed.

<a href="https://github.com/amueller/introduction_to_ml_with_python"><img src="assets/btn-python.svg" height="38" alt="Code and notebooks"></a>

---

## Which one should I open first?

| If you want to | Open |
| :-- | :-- |
| Get comfortable with vectors and matrices | *Applied Linear Algebra*, chapters 1 to 6 |
| Understand why gradient descent works | *Foundations of ML*, chapter 4, then *Convex Optimization*, chapter 9 |
| See PCA or clustering run in Python | *ML with Python*, chapter 3 |
| Prepare for an exam quickly | The [slides and solved questions](../Slides/README.md#practice-bank), then the chapters above for weak topics |

The books belong to their authors and publishers. Boyd and Vandenberghe offer both of their books free on their websites, with the publisher's permission.

[Slides and notes](../Slides/README.md) · [Course overview](../README.md) · [Semester overview](../../README.md)
