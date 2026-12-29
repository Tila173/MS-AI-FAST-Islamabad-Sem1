<img src="assets/banner.svg" width="100%" alt="Mathematical Foundations of AI (AI5002), core course. MS AI Semester 1, FAST Islamabad.">

The maths behind machine learning, for **Mathematical Foundations of AI (AI5002)** at FAST NUCES Islamabad. The course goes from cleaning data and fitting a line to training a neural network, with the optimization and probability needed along the way.

<img src="assets/stats-course.svg" width="100%" alt="8 topics, 45 slide and note files, 483 pages">

<p align="center">
<a href="Slides/README.md"><img src="assets/card-slides.svg" width="272" alt="Slides and notes: 43 files in 8 topics."></a>
<a href="Books/README.md"><img src="assets/card-books.svg" width="272" alt="Books and lecture notes: 4 books, matched to topics."></a>
<a href="#assignments"><img src="assets/card-assignments.svg" width="272" alt="Assignments and code: PCA, LDA and regularization."></a>
</p>

---

## The course map

<img src="assets/roadmap.svg" width="100%" alt="Course roadmap in eight stops: data, regression, logistic regression, convexity, optimizers, neural networks, probability and clustering.">

| | Topic | Main ideas | Why it matters |
| :-: | :-- | :-- | :-- |
| 1 | [Data and dimensions](#1-data-and-dimensions) | Preprocessing, PCA, LDA | Clean the data and keep what matters |
| 2 | [Regression and regularization](#2-regression-and-regularization) | Least squares, ridge, lasso, elastic net | Predict a number without overfitting |
| 3 | [Logistic regression](#3-logistic-regression) | Sigmoid, log-loss, softmax, evaluation | Predict a class with a probability |
| 4 | [Optimization foundations](#4-optimization-foundations) | Convexity, gradient, Hessian, optimality | Know when a minimum is the best one |
| 5 | [Optimization methods](#5-optimization-methods) | Gradient descent, Newton, Lagrange, Adam | Reach that minimum quickly |
| 6 | [Neural networks](#6-neural-networks) | Perceptron, forward pass, backpropagation | Learn patterns a line cannot |
| 7 | [Probability and statistics](#7-probability-and-statistics) | Distributions, Bayes, estimation, testing | Reason when things are uncertain |
| 8 | [Clustering](#8-clustering) | Distance measures, K-means | Find groups without labels |

The official outline has 14 parts: [course content](Slides/course_content.pdf). Here they are grouped into eight topics.

> [!TIP]
> Probability comes late in the outline, but logistic regression already uses it. If words like *likelihood* are new to you, read topic 7 before topic 3.

---

## 1. Data and dimensions

<img src="assets/scene-pca.svg" width="100%" alt="Principal component analysis: a cloud of points is projected onto the line where it spreads out most.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Data preprocessing and LDA](Slides/Data_handling_LDA.pptx) | Missing values, categorical data, and LDA explained with pictures | 14 |
| [Principal component analysis](Slides/PCA.pdf) | Why PCA works, its key steps, and an example with handwritten digits | 18 |
| [LDA by hand](Slides/summation%20and%20matrices.pdf) | Working out the within-class scatter matrix, one sample at a time | 4 |

**Read:** [Foundations of ML notes](Books/Mississipie_lecture_notes.pdf), chapters 6 and 7 · *ML with Python*, chapters 3 and 4<br>
**Practise:** [PCA and LDA assignment](#pca-and-lda) and the [LDA code](#practice-code)

---

## 2. Regression and regularization

<img src="assets/scene-lasso.svg" width="100%" alt="Lasso on the California housing data. As the penalty grows from 0.0001 to 10, the model keeps 12, 11, 6, 1 and then 0 of its 12 features.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Least squares](Slides/L4_31_08_26-1.pptx) | Finding the best line, and the matrix solution | 9 |
| [Ridge regression](Slides/Ridge%20regression.pptx) | Shrinking large coefficients, and choosing the penalty | 6 |
| [Lasso regression](Slides/Lasso%20rigression.pptx) | Setting weak coefficients to zero, with coordinate descent by hand | 6 |
| [Elastic net](Slides/Elastic%20net%20regression.pptx) | Combining ridge and lasso, and comparing all four models | 10 |
| [Regularization and generalization](Slides/Regularization_and_Generalization_Lecture.pdf) | Overfitting, bias and variance, dropout and early stopping | 15 |
| [Regression in depth](Slides/ychap23.pdf) | Textbook slides: geometry, QR factorization, kernel, ridge and L1 regression | 57 |
| [Worksheet](Slides/worksheet.pdf) | Practice questions on regression, ridge, lasso, elastic net, PCA and LDA | 5 |

**Read:** [Applied Linear Algebra](Books/vmls.pdf), chapters 12, 13 and 15 · *ML with Python*, chapter 2<br>
**Practise:** [Regularization assignment](#regression-and-regularization)

---

## 3. Logistic regression

<img src="assets/scene-sigmoid.svg" width="100%" alt="The sigmoid curve turns a score into a probability. Below the 0.5 threshold the answer is class 0, above it class 1.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Introduction](Slides/logistic%20regression.pdf) | Why a straight line fails for classes, the sigmoid, odds and log-odds | 11 |
| [The statistics behind it](Slides/Statistical%20concepts.pdf) | From sample space to likelihood, softmax and cross-entropy | 24 |
| [Training the model](Slides/L10_05_10_2026.pptx) | Maximum likelihood, log-loss and gradient descent, step by step | 7 |
| [Multiclass and evaluation](Slides/L_11_12_10_2026.pdf) | Softmax, confusion matrix, precision, recall, F1, ROC and AUC | 8 |
| [Practice worksheet](Slides/Logistic_Regression_Practice_Worksheet_and_Solutions.pdf) | Questions with fully worked solutions | 18 |

**Read:** [Foundations of ML notes](Books/Mississipie_lecture_notes.pdf), sections 5.1 and 5.2 · *ML with Python*, chapters 2 and 5<br>
**Practise:** the practice worksheet above

---

## 4. Optimization foundations

<img src="assets/scene-convex.svg" width="100%" alt="On a convex curve gradient descent reaches the lowest point. On a non-convex curve it can stop at a local minimum.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Optimization foundations](Slides/Optimization%20Foundations_14_10_2026.pdf) | Objectives, linear and nonlinear problems, convexity, gradient and Hessian | 10 |
| [How the ideas connect](Slides/Overall_connection.pdf) | Level sets, gradient, Hessian and convexity in one story | 16 |
| [Level sets](Slides/level_sets.pdf) | Level sets and sublevel sets, with graphs | 8 |
| [Level sets and convexity](Slides/level_convexity.pdf) | How the shapes differ for convex and non-convex functions | 10 |
| [Tests for convexity](Slides/first_second_test_convexity.pdf) | First-order and second-order tests, with solved examples | 12 |
| [Optimality conditions](Slides/first_Second_optimiality.pdf) | How to check that a point is really a minimum | 15 |
| [Types of Hessian](Slides/Definitie_indef_hessian.pdf) | Positive definite, semidefinite and indefinite matrices | 10 |

**Read:** [Convex Optimization](Books/bv_cvxbook.pdf), chapters 2 to 4 · [Applied Linear Algebra](Books/vmls.pdf), appendix C<br>
**Practise:** the solved examples inside each file

---

## 5. Optimization methods

<img src="assets/scene-learning-rate.svg" width="100%" alt="Gradient descent with three learning rates. Too small is slow, about right reaches the minimum, too large jumps further away.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Learning rate](Slides/learning_rate.pdf) | Too small, about right and too large, with numbers | 13 |
| [Gradient descent, solved](Slides/gradient_descent_optimal_solution_solved.pdf) | One problem worked through several steps | 4 |
| [Batch, stochastic and mini-batch](Slides/lecture_1_gradient_descent_variants.pdf) | Three ways to use the data, compared on one example | 9 |
| [Newton's method](Slides/lecture_2_newtons_method.pdf) | Using curvature to take better steps | 5 |
| [Constraints and Lagrange multipliers](Slides/lecture_3_constrained_optimization.pdf) | Equality and inequality constraints, and KKT conditions | 6 |
| [Momentum to Adam](Slides/Numerical_Optimization_for_Machine_Learning_Lecture.pdf) | Momentum, Nesterov, AdaGrad, RMSProp, Adam and conditioning | 12 |
| [Why AdaGrad?](Slides/L_26_10_2026.pdf) | A short note comparing it with plain gradient descent | 5 |
| [Practice exam](Slides/Optimization_Practice_Questions_and_Worked_Solutions.pdf) | Questions first, then worked solutions | 8 |
| [Scenario questions](Slides/optimization_20_scenario_questions_solutions.pdf) | Real-life problems with step-by-step solutions | 6 |

**Read:** [Convex Optimization](Books/bv_cvxbook.pdf), chapters 5, 9 and 10 · [Foundations of ML notes](Books/Mississipie_lecture_notes.pdf), chapter 4<br>
**Practise:** the practice exam and scenario questions above

---

## 6. Neural networks

<img src="assets/scene-backprop.svg" width="100%" alt="A small neural network. The forward pass makes a prediction, then the backward pass sends the error back to update the weights.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Perceptron, solved](Slides/perceptron_weight_updates.pdf) | Learning a logic gate, one weight update at a time | 4 |
| [Foundations of neural networks](Slides/Mathematical_Foundations_of_Neural_Networks.pdf) | Neurons, activation functions, forward propagation and loss | 12 |
| [Neural networks, second set of notes](Slides/lecture%20%281%29.pdf) | The same topics in a shorter form, with practice questions | 8 |
| [Backpropagation](Slides/Backpropagation_and_Training_Neural_Networks.pdf) | The chain rule, training, and vanishing or exploding gradients | 14 |
| [Deriving the gradients](Slides/backprop_gradient_derivation.pdf) | Every gradient of a small network, with numbers | 5 |
| [One complete training step](Slides/neural_network_full_example.pdf) | Forward pass, loss, backpropagation and update for a 2-2-1 network | 5 |

**Read:** [Foundations of ML notes](Books/Mississipie_lecture_notes.pdf), chapters 3 and 9<br>
**Practise:** redo the 2-2-1 network on paper with your own numbers

---

## 7. Probability and statistics

<img src="assets/scene-clt.svg" width="100%" alt="The central limit theorem with dice. One die gives a flat chart. The average of more dice forms a bell curve.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Complete lecture](Slides/Probability_Statistics_for_AI_Complete_Lecture.pdf) | 22 topics, from random variables to Naive Bayes | 14 |
| [Full lecture, second version](Slides/Probability_Statistics_for_AI_Full_Lecture.pdf) | The same 22 topics with different examples | 12 |
| [Bayes' theorem practice](Slides/Bayes_Theorem.pdf) | Questions with step-by-step solutions | 13 |
| [50 solved questions](Slides/Probability_Statistics_Solved_Questions.pdf) | Covariance, expectation, variance, correlation and total probability | 24 |

**Read:** [Convex Optimization](Books/bv_cvxbook.pdf), section 7.1, for maximum likelihood and MAP<br>
**Practise:** the two question sets above

---

## 8. Clustering

<img src="assets/scene-distance.svg" width="100%" alt="Two ways to measure the distance from A to B. Manhattan distance follows the grid and is 7. Euclidean distance is the straight line and is 5.">

| File | What you will learn | Pages |
| :-- | :-- | :-: |
| [Unsupervised learning and clustering](Slides/unsupervised_learning_lecture.pdf) | Distance measures and K-means, with worked numbers | 8 |

**Read:** [Foundations of ML notes](Books/Mississipie_lecture_notes.pdf), chapter 8 · [Applied Linear Algebra](Books/vmls.pdf), chapter 4 · *ML with Python*, chapter 3<br>
**Practise:** the [clustering slides](../Advance%20AI/Slides/README.md#6-clustering) from Advanced AI

---

## Assignments

### Regression and regularization

**Task:** compare linear, ridge, lasso and elastic net regression on the California housing dataset (20,640 areas), and explain how the penalty changes each model.

| Model | Features kept | Typical error on new data |
| :-- | :-: | :-: |
| Linear | 12 of 12 | $70,059 |
| Ridge (0.01) | 12 of 12 | $69,865 |
| Lasso (0.01) | 11 of 12 | $69,982 |
| Elastic net (0.01, 0.01) | 10 of 12 | $70,059 |

- **With plenty of data,** all four models perform almost the same. Lasso and elastic net do it with fewer features.
- **With only 150 training rows and 44 features,** a ridge penalty cut the test error from 6.42 to 0.74 (in units of $100,000).
- **Lesson:** regularization helps most when data is scarce compared with the number of features.

<sub>Typical error is the test RMSE. The number in brackets is the penalty.</sub>

### PCA and LDA

**Task:** build PCA without a ready-made function, use it to compress images of digits, and work through the maths of LDA by hand. [Read the questions](Assignments/Share%20PCA_LDA_Assignment_Questions-1.docx)

### Practice code

| File | What it shows |
| :-- | :-- |
| [Data preprocessing](Assignments/Data_preprocesing) | Ordinal and one-hot encoding, by hand and with scikit-learn |
| [LDA step by step](Assignments/LDA_Example) | Fisher's LDA on six points, with every calculation printed |
| [LDA on the Iris dataset](Assignments/LDA_IRIS) | The full method on real data, from four features to two |
| [LDA with scikit-learn](Assignments/LDA_Iris_direct_commands) | The same result in a few lines |

> [!NOTE]
> These four files are Python scripts saved without an extension. Add `.py` to the name after you download one, then run it.

---

## Books

| Book | Best for | More from the authors |
| :-- | :-- | :-: |
| [Introduction to Applied Linear Algebra](Books/vmls.pdf), Boyd and Vandenberghe | Vectors, matrices and least squares | [Website](https://web.stanford.edu/~boyd/vmls/) |
| [Convex Optimization](Books/bv_cvxbook.pdf), Boyd and Vandenberghe | Convexity, optimality and algorithms | [Website](https://web.stanford.edu/~boyd/cvxbook/) |
| [Mathematical Foundations of Machine Learning](Books/Mississipie_lecture_notes.pdf), Seongjai Kim | Lecture notes on many of the same topics, with Python | [Videos](https://www.youtube.com/@mathtalent) |
| *Introduction to Machine Learning with Python*, Müller and Guido | Trying the ideas in code | [Code](https://github.com/amueller/introduction_to_ml_with_python) |

---

## How to study this course

1. **Do one small example by hand** for every formula. Most files here have a solved one to follow.
2. **Then run it in Python** and check that the numbers match.
3. **Ask what each symbol does.** What happens if the penalty or the learning rate doubles?
4. **Finish with the practice files** before looking at the solutions.

The slides and books belong to their authors and are shared here for study. Use the assignments to learn, not to submit as your own.

[Slides and notes](Slides/README.md) · [Books](Books/README.md) · [Advanced AI](../Advance%20AI/README.md) · [Semester overview](../README.md)
