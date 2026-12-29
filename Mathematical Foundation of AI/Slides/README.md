<img src="assets/banner.svg" width="100%" alt="Slides and Notes. Mathematical Foundations of AI, MS AI Semester 1, FAST Islamabad.">

All 43 slide decks, notes and practice sets for **Mathematical Foundations of AI (AI5002)** at FAST NUCES Islamabad, in the order that works best for study. Each topic has a picture of the main idea, one formula to remember and a quick question to test yourself.

<img src="../assets/roadmap.svg" width="100%" alt="Course roadmap in eight stops: data, regression, logistic regression, convexity, optimizers, neural networks, probability and clustering.">

**Jump to:** [1. Data and dimensions](#1-data-and-dimensions) · [2. Regression and regularization](#2-regression-and-regularization) · [3. Logistic regression](#3-logistic-regression) · [4. Optimization foundations](#4-optimization-foundations) · [5. Optimization methods](#5-optimization-methods) · [6. Neural networks](#6-neural-networks) · [7. Probability and statistics](#7-probability-and-statistics) · [8. Clustering](#8-clustering) · [Practice bank](#practice-bank)

> [!TIP]
> Files are numbered in reading order. Open number 1 first, even if its file name looks out of order. The [course content](course_content.pdf) file lists everything covered in class.

---

## 1. Data and dimensions

Clean the data first, then keep only the directions that matter.

<img src="assets/scene-lda.svg" width="100%" alt="Linear discriminant analysis: six points from two classes are projected onto a line that keeps the classes apart.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Data preprocessing and LDA](Data_handling_LDA.pptx) | Slides | Missing values, categorical data, then LDA in pictures | 14 |
| 2 | [Principal component analysis](PCA.pdf) | Slides | The key steps of PCA, tested on handwritten digits | 18 |
| 3 | [LDA by hand](summation%20and%20matrices.pdf) | Worked example | From the summation formula to the within-class scatter matrix | 4 |

**The formula to remember**

```math
J(w) = \frac{w^T S_B\, w}{w^T S_W\, w}
```

LDA makes the distance between classes (top) large and the spread inside each class (bottom) small.

<details>
<summary><b>Check yourself:</b> Can PCA tell you which class a point belongs to?</summary>
<br>

No. PCA never sees the class labels. It only looks for the directions where the data varies most. LDA is the one that uses labels.

</details>

---

## 2. Regression and regularization

Fit a line, then stop it from fitting the noise.

<img src="assets/scene-ridge-lasso.svg" width="100%" alt="The error circles grow until they touch the penalty shape. With ridge, a circle, both weights stay above zero. With lasso, a diamond, they touch at a corner, so one weight becomes zero.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Least squares](L4_31_08_26-1.pptx) | Slides | The best line, and the matrix solution | 9 |
| 2 | [Ridge regression](Ridge%20regression.pptx) | Slides | Shrinking large weights, and how to choose the penalty | 6 |
| 3 | [Lasso regression](Lasso%20rigression.pptx) | Slides | Setting weights to zero, with coordinate descent by hand | 6 |
| 4 | [Elastic net](Elastic%20net%20regression.pptx) | Slides | Ridge and lasso together, and a comparison of all four | 10 |
| 5 | [Regularization and generalization](Regularization_and_Generalization_Lecture.pdf) | Notes | Overfitting, bias and variance, dropout, early stopping, with exercises | 15 |
| 6 | [Regression in depth](ychap23.pdf) | Textbook slides | Geometry, QR factorization, and kernel, ridge and L1 regression | 57 |
| 7 | [Worksheet](worksheet.pdf) | Practice | Questions on regression, ridge, lasso, elastic net, PCA and LDA | 5 |

**The formula to remember**

```math
\min_{\beta}\; \lVert y - X\beta \rVert^2 + \lambda_1 \lVert \beta \rVert_1 + \lambda_2 \lVert \beta \rVert_2^2
```

One formula for four models. Both penalties zero gives least squares, only the second gives ridge, only the first gives lasso, and both give elastic net.

<details>
<summary><b>Check yourself:</b> Why does lasso remove features when ridge does not?</summary>
<br>

The lasso penalty has corners on the axes, as in the picture above. The best answer often lands on a corner, where one weight is exactly zero. The ridge penalty is round, so there is no corner to land on.

</details>

---

## 3. Logistic regression

Predict a class, and say how sure you are.

<img src="assets/scene-softmax.svg" width="100%" alt="Softmax turns the scores 2, 1 and 0 into the probabilities 66.5, 24.5 and 9.0 percent.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Introduction](logistic%20regression.pdf) | Slides | Why a straight line fails, the sigmoid, odds and log-odds | 11 |
| 2 | [The statistics behind it](Statistical%20concepts.pdf) | Notes | From sample space to likelihood, softmax and cross-entropy | 24 |
| 3 | [Training the model](L10_05_10_2026.pptx) | Slides | Maximum likelihood, log-loss and gradient descent | 7 |
| 4 | [Multiclass and evaluation](L_11_12_10_2026.pdf) | Slides | Softmax, confusion matrix, precision, recall, F1, ROC and AUC | 8 |
| 5 | [Practice worksheet](Logistic_Regression_Practice_Worksheet_and_Solutions.pdf) | Practice | Questions on every part of the topic, fully solved | 18 |

**The formula to remember**

```math
p_k = \frac{e^{z_k}}{\sum_{j} e^{z_j}}
```

Softmax. With only two classes it becomes the sigmoid.

<details>
<summary><b>Check yourself:</b> The scores are 2, 1 and 0. If you add 5 to all three, what happens to the probabilities?</summary>
<br>

Nothing. Softmax only cares about the differences between scores, so they stay at 66.5%, 24.5% and 9.0%.

</details>

---

## 4. Optimization foundations

Before looking for the lowest point, know what shape you are standing on.

<img src="assets/scene-hessian.svg" width="100%" alt="Three surfaces. A positive definite Hessian gives a bowl with a minimum, a negative definite one gives a dome with a maximum, and an indefinite one gives a saddle.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Optimization foundations](Optimization%20Foundations_14_10_2026.pdf) | Slides | Objectives, linear and nonlinear problems, convexity, gradient and Hessian | 10 |
| 2 | [How the ideas connect](Overall_connection.pdf) | Notes | Level sets, gradient, Hessian and convexity in one story | 16 |
| 3 | [Level sets](level_sets.pdf) | Notes | Level sets and sublevel sets, with graphs | 8 |
| 4 | [Level sets and convexity](level_convexity.pdf) | Notes | How the shapes differ for convex and non-convex functions | 10 |
| 5 | [Tests for convexity](first_second_test_convexity.pdf) | Notes | First-order and second-order tests, with solved examples | 12 |
| 6 | [Optimality conditions](first_Second_optimiality.pdf) | Notes | How to check that a point is really a minimum | 15 |
| 7 | [Types of Hessian](Definitie_indef_hessian.pdf) | Notes | Positive definite, semidefinite and indefinite matrices | 10 |

**The formula to remember**

```math
\nabla f(x^*) = 0 \quad \text{and} \quad \nabla^2 f(x^*) \succ 0
```

If the gradient is zero and the Hessian is positive definite, the point is a local minimum.

<details>
<summary><b>Check yourself:</b> The gradient is zero at a point. Is it a minimum?</summary>
<br>

Not always. It could be a minimum, a maximum or a saddle point. Check the Hessian to find out.

</details>

---

## 5. Optimization methods

Different ways to walk downhill, from plain gradient descent to Adam.

<img src="assets/scene-momentum.svg" width="100%" alt="Three steps on the same curve from x equals 4. Plain gradient descent reaches 2.05, momentum reaches 1.21, closer to the minimum at 0.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Learning rate](learning_rate.pdf) | Notes | Too small, about right and too large, with numbers | 13 |
| 2 | [Gradient descent, solved](gradient_descent_optimal_solution_solved.pdf) | Worked example | One problem, several steps, and a comparison with Newton | 4 |
| 3 | [Batch, stochastic and mini-batch](lecture_1_gradient_descent_variants.pdf) | Notes | Three ways to use the data, compared on one example | 9 |
| 4 | [Newton's method](lecture_2_newtons_method.pdf) | Notes | Using curvature to take better steps | 5 |
| 5 | [Constraints and Lagrange multipliers](lecture_3_constrained_optimization.pdf) | Notes | Equality and inequality constraints, and KKT conditions | 6 |
| 6 | [Momentum to Adam](Numerical_Optimization_for_Machine_Learning_Lecture.pdf) | Notes | Momentum, Nesterov, AdaGrad, RMSProp, Adam and conditioning | 12 |
| 7 | [Why AdaGrad?](L_26_10_2026.pdf) | Notes | A short comparison with plain gradient descent | 5 |
| 8 | [Practice exam](Optimization_Practice_Questions_and_Worked_Solutions.pdf) | Practice | 8 questions first, then 8 worked solutions | 8 |
| 9 | [Scenario questions](optimization_20_scenario_questions_solutions.pdf) | Practice | 20 real-life problems, solved step by step | 6 |

**The formula to remember**

```math
\theta_{t+1} = \theta_t - \eta\, \nabla J(\theta_t)
```

Take a small step downhill. Most methods in this list change either the step size or the direction.

<details>
<summary><b>Check yourself:</b> Newton's method solves f(x) = x² − 4x + 5 in one step from 0. Why?</summary>
<br>

The curve is a perfect parabola, and Newton fits a parabola at every step. So the first guess is already exact: it jumps straight to x = 2.

</details>

---

## 6. Neural networks

From one neuron to a full training step.

<img src="assets/scene-perceptron.svg" width="100%" alt="A perceptron learns the OR function. After 5 updates all four points are on the correct side of the line.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Perceptron, solved](perceptron_weight_updates.pdf) | Worked example | Learning OR, one weight update at a time | 4 |
| 2 | [Foundations of neural networks](Mathematical_Foundations_of_Neural_Networks.pdf) | Notes | Neurons, activation functions, forward propagation and loss | 12 |
| 3 | [Foundations, second version](lecture%20%281%29.pdf) | Notes | The same topics in a shorter form, with practice questions | 8 |
| 4 | [Backpropagation](Backpropagation_and_Training_Neural_Networks.pdf) | Notes | The chain rule, training, and vanishing or exploding gradients | 14 |
| 5 | [Deriving the gradients](backprop_gradient_derivation.pdf) | Worked example | Every gradient of a small network, with numbers | 5 |
| 6 | [One complete training step](neural_network_full_example.pdf) | Worked example | Forward pass, loss, backpropagation and update | 5 |

**The formula to remember**

```math
\frac{\partial L}{\partial w} = \frac{\partial L}{\partial a} \cdot \frac{\partial a}{\partial z} \cdot \frac{\partial z}{\partial w}
```

The chain rule. Backpropagation is this line, repeated from the last layer to the first.

<details>
<summary><b>Check yourself:</b> Can one perceptron learn XOR?</summary>
<br>

No. A perceptron draws a single straight line, and no single line separates the XOR points. You need a hidden layer.

</details>

---

## 7. Probability and statistics

How to reason when you are not certain.

<img src="assets/scene-bayes.svg" width="100%" alt="Bayes' theorem with 1,000 people. 20 are ill and 19 of them test positive. 98 of the 980 healthy people also test positive. Only 19 of 117 positives, about 16 percent, are really ill.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Complete lecture](Probability_Statistics_for_AI_Complete_Lecture.pdf) | Notes | 22 topics, from random variables to Naive Bayes | 14 |
| 2 | [Full lecture, second version](Probability_Statistics_for_AI_Full_Lecture.pdf) | Notes | The same 22 topics with different examples | 12 |
| 3 | [Bayes' theorem](Bayes_Theorem.pdf) | Practice | 21 questions, each solved line by line | 13 |
| 4 | [Solved questions](Probability_Statistics_Solved_Questions.pdf) | Practice | 50 on covariance, expectation, variance, correlation and total probability | 24 |

**The formula to remember**

```math
P(A \mid B) = \frac{P(B \mid A)\, P(A)}{P(B)}
```

Bayes' theorem. It turns "how likely is this result if you are ill" into "how likely are you to be ill, given this result".

<details>
<summary><b>Check yourself:</b> The test above finds 95% of ill people. Why is a positive result only 16% reliable?</summary>
<br>

Because very few people are ill to begin with. The 98 false alarms from healthy people outnumber the 19 correct results. This is question 1 of the Bayes practice set.

</details>

---

## 8. Clustering

Find groups when nobody has labelled the data.

<img src="assets/scene-kmeans.svg" width="100%" alt="K-means on four students. The two centres move until A and B form one group and C and D the other.">

| | Open this | Type | What is inside | Pages |
| :-: | :-- | :-- | :-- | :-: |
| 1 | [Unsupervised learning and clustering](unsupervised_learning_lecture.pdf) | Notes | Euclidean, Manhattan and cosine distance, then K-means | 8 |

**The formula to remember**

```math
\min \sum_{k=1}^{K} \sum_{x \in C_k} \lVert x - \mu_k \rVert^2
```

K-means keeps every point as close as possible to the centre of its own group.

<details>
<summary><b>Check yourself:</b> Will K-means always find the best groups?</summary>
<br>

Not always. The result depends on where the centres start, so it is usual to run it several times and keep the best one.

</details>

---

## Practice bank

The question sets, in one place. All of them include solutions except the worksheet.

| Practice set | Topic | Questions |
| :-- | :-- | :-: |
| [Solved questions](Probability_Statistics_Solved_Questions.pdf) | Probability and statistics | 50 |
| [Bayes' theorem](Bayes_Theorem.pdf) | Probability and statistics | 21 |
| [Scenario questions](optimization_20_scenario_questions_solutions.pdf) | Optimization methods | 20 |
| [Practice exam](Optimization_Practice_Questions_and_Worked_Solutions.pdf) | Optimization methods | 8 |
| [Logistic regression worksheet](Logistic_Regression_Practice_Worksheet_and_Solutions.pdf) | Logistic regression | 13 |
| [Worksheet](worksheet.pdf) | Regression, PCA and LDA | Mixed |

---

## How to use these files

1. **Look at the picture** at the top of the topic and explain it in your own words.
2. **Read file number 1,** then go down the list. Stop when you can solve the examples yourself.
3. **Redo one worked example on paper** without looking.
4. **Open the practice bank** and time yourself.

> [!NOTE]
> Two topics have a "second version" of the same notes. You only need one. Use the other if an explanation is not clear.

The slides and notes belong to their authors and are shared here for study.

[Books](../Books/README.md) · [Course overview](../README.md) · [Semester overview](../../README.md)
