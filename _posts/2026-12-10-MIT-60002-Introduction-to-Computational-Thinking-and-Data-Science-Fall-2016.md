---
layout: post
comments: true
title: MIT 6.0002 Introduction to Computational Thinking and Data Science, Fall 2016
tags: [mit, computer-science, data-science]
color: black
author: Ryan
feature-img: "assets/img/pexels/mit-60002-intro-data-science-fall-2016-1340x750.webp"
thumbnail: "assets/thumbnails/pexels/mit-60002-intro-data-science-fall-2016-960x540.webp"
categories: [cscourses]
excerpt_separator: <!--more-->
videos:
  - url: https://www.youtube.com/watch?v=C1lhuz6pZC0
    title: 1. Introduction, Optimization Problems
  - url: https://www.youtube.com/watch?v=uK5yvoXnkSk
    title: 2. Optimization Problems
  - url: https://www.youtube.com/watch?v=V_TulH374hw
    title: 3. Graph-theoretic Models
  - url: https://www.youtube.com/watch?v=-1BnXEwHUok
    title: 4. Stochastic Thinking
  - url: https://www.youtube.com/watch?v=6wUD_gp5WeE
    title: 5. Random Walks
  - url: https://www.youtube.com/watch?v=OgO1gpXSUzU
    title: 6. Monte Carlo Simulation
  - url: https://www.youtube.com/watch?v=rUxP7TM8-wo
    title: 7. Confidence Intervals
  - url: https://www.youtube.com/watch?v=soZv_KKax3E
    title: 8. Sampling and Standard Error
  - url: https://www.youtube.com/watch?v=vIFKGFl1Cn8
    title: 9. Understanding Experimental Data
  - url: https://www.youtube.com/watch?v=fQvg-hh9dUw
    title: 10. Understanding Experimental Data (cont.)
  - url: https://www.youtube.com/watch?v=h0e2HAPTGF4
    title: 11. Introduction to Machine Learning
  - url: https://www.youtube.com/watch?v=esmzYhuFnds
    title: 12. Clustering
  - url: https://www.youtube.com/watch?v=eg8DJYwdMyg
    title: 13. Classification
  - url: https://www.youtube.com/watch?v=K2SC-WPdT6k
    title: 14. Classification and Statistical Sins
  - url: https://www.youtube.com/watch?v=iOZVbILaIZc
    title: 15. Statistical Sins and Wrap Up
---
MIT 6.0002 Introduction to Computational Thinking and Data Science explores how computational models and statistical reasoning help understand complex real-world phenomena.
The course covers optimization, graph-theoretic models, stochastic thinking, random walks, Monte Carlo simulations, confidence intervals, and experimental data analysis.
Building on these foundations, it introduces core machine learning concepts including clustering and classification while highlighting common statistical pitfalls.

---
<!--more-->

**📋 Quick Course Facts**

| Feature | Detail |
| --- | --- |
| **Institution** | MIT |
| **Course Code** | 6.0002 Fall 2016 |
| **Instructors** | Eric Grimson, John Guttag |
| **Primary Language** | Python |
| **Prerequisites** | 6.0001 or equivalent |

---
{% include video-series.html %}
---
**Table of Contents**
* TOC
{:toc}

---

### Lecture 1: Introduction and Optimization Problems

* **Course goals and computational models:** 6.0002 builds programming maturity and introduces computational thinking for data science, moving beyond basic programming to conceptual and algorithmic material supported by problem sets and readings.
* **Optimization model structure:** An optimization problem has an objective function to maximize or minimize plus a set of constraints that eliminate infeasible solutions, e.g. a shortest travel route under time or budget limits.
* **Knapsack problem formulation:** The 0/1 knapsack selects a subset of items with values and weights to maximize total value without exceeding capacity $$W$$, represented by a binary vector $$v$$ where $$v_i \in \{0,1\}$$ indicates whether item $$i$$ is taken.
* **Brute force limits and greedy introduction:** Enumerating the power set is correct but exponential and impractical for large $$n$$; the 0/1 knapsack is inherently exponential, motivating greedy heuristics that pick locally best items by value, weight, or density but can miss the global optimum.

---

### Lecture 2: Brute-Force Search and Dynamic Programming

* **Greedy trade-offs:** Greedy algorithms are easy to implement and fast (often $$O(n \log n)$$ for sorting-based choices) but do not guarantee an optimal solution for 0/1 knapsack and give no bound on solution quality; different definitions of best (value, cost, density) produce different results.
* **Search tree brute force:** Optimal solutions can be found by exploring a decision tree where each level takes or skips an item, generating all combinations and pruning infeasible ones; correctness is guaranteed but complexity is exponential and quickly becomes infeasible.
* **Dynamic programming for knapsack:** Dynamic programming exploits optimal substructure and overlapping subproblems by memoizing results keyed by remaining items and available capacity, avoiding repeated computation and often turning exponential search into a practical calculation.
* **Practical takeaway:** Many important problems are optimization problems; greedy gives adequate but often non-optimal answers, while dynamic programming always gives a correct result and is frequently fast when the state space (items times capacity) stays manageable.

---

### Lecture 3: Graph-Theoretic Models and Search

* **Graphs as computational models:** Graphs generalize decision trees to represent networks of entities (nodes or vertices) and relationships (edges), supporting models of road maps, social networks, and problem-solving state spaces.
* **Graph representation and operations:** An adjacency-list implementation maps each node to a list of neighbors, supporting adding nodes and edges, checking connectivity, listing children, and retrieving nodes by name; edges can be directed, undirected, or weighted.
* **Depth-first search:** DFS follows one path as deep as possible before backtracking and is useful for path existence, but the first path found is not guaranteed shortest even in an unweighted graph.
* **Breadth-first search and shortest paths:** BFS explores nodes in increasing distance from the source using a queue, guaranteeing the shortest path by number of edges on unweighted graphs; weighted shortest paths need cost-aware methods since BFS alone is insufficient.

---

### Lecture 4: Stochastic Thinking and Random Processes

* **Determinism versus uncertainty:** Unlike deterministic programs that always return the same output for a given input, many real systems are unpredictable; stochastic models reason with probabilities rather than certainties.
* **Probability and random variables:** Stochastic processes have uncertain outcomes described by probability distributions; simulations represent events like coin flips or dice rolls with random variables and estimate probabilities empirically when analytic solutions are hard.
* **Simulation and pseudo-randomness:** Computers generate pseudo-random numbers from deterministic algorithms seeded (often by the clock), making runs reproducible with a fixed seed while still supporting Monte Carlo-style approximation of probabilistic behavior.
* **Why simulation is useful:** Simulation answers what-if questions for mathematically intractable systems such as the birthday problem, allows iterative model refinement, and yields approximate but useful insight when closed-form analysis is unavailable.

---

### Lecture 5: Random Walks and Simulation

* **Random walk motivation:** Random walks model stochastic movement in domains like stock prices, molecular diffusion (Brownian motion), and other physical processes; simulating random steps helps study how distance from the origin changes with the number of steps.
* **Object-oriented simulation design:** The lecture builds a reusable framework with classes for Location, Field, and Drunk variants such as UsualDrunk and MasochisticDrunk, separating concerns and enabling experiments with different movement biases.
* **Empirical walk behavior:** Many trials show expected distance from the origin grows with the number of steps (roughly $$\sqrt{n}$$ for an unbiased walk), while biased drunks drift farther; simulation exposes trends invisible in single runs.
* **Visualization with plotting:** Pylab/matplotlib plots of distance versus step count reveal means, dispersion, and bias effects, making simulation results interpretable and communicating model behavior clearly.

---

### Lecture 6: Monte Carlo Simulation

* **Monte Carlo method:** Invented by Stanislaw Ulam while recovering from illness, wondering about Solitaire winning probability; when combinatorics proved too complex, he suggested simulating many hands on a computer; John von Neumann encouraged using ENIAC machine, showing simulation can replace physical repeated trials.
* **Population and sample:** Population = universe of all possible examples (e.g., all possible Solitaire games); sample = proper subset drawn at random; key principle = if sample chosen at random, it will tend to exhibit same properties as population from which drawn; demonstrated with coin flipping where observed frequency of heads becomes best guess for next flip probability.
* **Law of Large Numbers & variance:** As number of trials increases, observed fraction converges to true probability; illustrated with roulette: 100 spins highly variable (returns -100%, +44%, +28%), but 1 million spins much closer to expected value (~0); gambler's fallacy (belief deviations will even out) incorrectly confused with regression to the mean (after extreme event, next likely less extreme); European roulette adds single green zero, American adds double zero, tilting odds further toward casino.
* **Confidence intervals via empirical rule:** For 95% confidence, use ±1.96 standard deviations; demonstrated with roulette return estimates: 20 trials of 1,000 spins each gives wide CI including true value; 1 million spins gives much tighter CI; confidence interval means that if infinite trials conducted, 95% would contain true parameter; empirical rule assumes zero mean estimation error and normally distributed errors.

---

### Lecture 7: Confidence Intervals

* **Empirical rule assumptions:** Works under two conditions: (1) mean estimation error is zero (equally likely to guess high as low), (2) distribution of errors is normal (Gaussian), named after astronomer Carl Gauss; normal distributions easy to generate in Python via random.gauss(mu, sigma).
* **Central Limit Theorem (CLT):** Given sufficiently large sample, three things hold: (1) means of samples approximately normally distributed regardless of original distribution shape, (2) mean of sample means close to population mean, (3) variance of sample means close to population variance divided by sample size n; demonstrated with die rolls (uniform 0-5): single die gives flat distribution, but mean of 50 dice becomes approximately Gaussian with much smaller standard deviation.
* **CLT justifies empirical rule for non-normal data:** Even when original data not normal (e.g., roulette returns are uniform), CLT allows using empirical rule on sample means to compute confidence intervals; as sample size grows, distribution of means becomes more normal; illustrated with roulette: 200 spins not normal but close enough in main region that empirical rule applies.
* **Finding π via Monte Carlo:** Historical proposal by French mathematicians Buffon and Laplace; drop random needles in circle inscribed in square; ratio of needles in circle to total needles equals area ratio; π = 4 × (needles in circle / needles in square); demonstrated simulation shows estimates converge toward true π but need sanity checks; key insight: statistics can indicate reproducibility but not whether simulation is accurate model of reality.

---

### Lecture 8: Sampling and Standard Error

* **Probability sampling:** Goal is making claims about population via random samples; simple random sampling (each member has equal probability of inclusion, no bias) versus stratified sampling (partition population into subgroups, take simple random sample from each proportional to size); stratified used to ensure representation of small subgroups and can reduce required sample size.
* **Central Limit Theorem in practice:** Demonstrated with US temperature data (~422K points): 1000 samples of 100 points shows distribution of sample means ~ normal (CLT); population mean = 16.3, sample mean = 16.3; CI for mean high temp = 16.28 ± 1.96 × 0.94 (std of sample means) = 14.5 to 18.1; increasing sample count (e.g., 1000→2000) barely changes std dev; increasing sample size (per sample) significantly reduces std dev (e.g., 0.94 to 0.66).
* **Standard Error (SEM):** Formula = σ / √n where σ = population std dev and n = sample size; allows CI estimation from a single sample using sample std dev (σ̂) to approximate population std dev (σ); sample std dev approximates population std dev well when sample size is large enough (e.g., >500); works for uniform, normal, and exponential distributions (skewed distributions need more samples).

---

### Lecture 9: Understanding Experimental Data

* **Fitting models to data:** Central task is understanding relationships between measured quantities (dependent and independent variables); real data is noisy, so goal is to find best model that explains phenomena and predicts future behavior; linear regression is a common starting point, fitting $$y = mx + b$$ using least-squares minimization to reduce residual error.
* **Evaluating fit quality:** Mean squared error (MSE) and $$R^2$$ (coefficient of determination) assess model performance; $$R^2$$ indicates proportion of variance explained by model (1.0 is perfect fit), but high $$R^2$$ on training data does not guarantee good prediction on unseen data; visual inspection of residuals helps detect systematic bias or non-linear patterns.
* **Overfitting and model complexity:** Higher-degree polynomial models can fit training data better but may overfit noise; fitting a degree-16 polynomial to noisy data can yield lower training error yet worse generalization than simpler models; balance complexity with predictive power by preferring simpler models (Occam's razor) when performance is comparable.
* **Validation strategy:** Use holdout or cross-validation to test model on data not used for fitting; check for systematic structure in residuals; understand experimental conditions (measurement error, bias) to avoid misinterpreting randomness as signal; models should be explainable and grounded in domain knowledge, not just numerically optimal.

---

### Lecture 10: Understanding Experimental Data (cont.)

* **Model validation recap:** Previous lecture emphasized fitting models to experimental data (physical, biological, social) to explain phenomena and quantify uncertainty; key puzzle was whether a high-order polynomial fit (e.g., order 16) truly captures underlying trend or merely overfits noise in observations.
* **Cross-validation and generalization:** A good model must predict unseen data, not just fit training points; splitting data into training and test sets reveals overfitting (low training error but high test error); choosing model complexity involves trade-off between bias (underfitting) and variance (overfitting).
* **Residual analysis:** Inspecting residuals (differences between observed and predicted values) helps detect model misspecification; random, patternless residuals suggest adequate model form, while systematic structure indicates missing terms or wrong functional form; outliers can strongly influence least-squares fits.
* **Practical modeling workflow:** Start with simple hypothesis (e.g., linear), fit parameters, evaluate with $$R^2$$ and error metrics, then test on held-out data; prefer interpretable models grounded in domain theory; when data is limited or noisy, use confidence intervals and statistical reasoning (CLT, standard error) to report uncertainty in parameter estimates and predictions.

---

### Lecture 11: Introduction to Machine Learning

* **Supervised learning:** Model is trained on labeled examples where each input vector $$x$$ has a known target output $$y$$, learning a function $$f$$ that maps inputs to outputs, then applying $$f$$ to new, unseen data without labels.

* **Learning problem formulation:** The goal is to find a hypothesis $$h$$ from a set $$H$$ of possible hypotheses that best fits the training data while generalizing well to new examples, balancing between underfitting (high bias) and overfitting (high variance).

* **Unsupervised learning:** Models are trained on unlabeled data where only input vectors $$x$$ are available, finding hidden structures like clusters, manifolds, or distributions without pre-specified output categories, used in tasks such as dimensionality reduction, anomaly detection, and generative modeling.

* **Learning algorithms:** Algorithms such as linear regression, k-nearest neighbors, decision trees, support vector machines, and neural networks implement different strategies for approximating the target function from finite data, with trade-offs in expressivity, interpretability, training time, and quality of learned model.

---

### Lecture 12: Clustering

* **K-means clustering:** Partitions $$n$$ data points into $$k$$ clusters by minimizing the sum of squared Euclidean distances from each point to its assigned cluster centroid, iteratively reassigning points to the nearest centroid then recomputing centroids until convergence, with initial centroid selection affecting final solution quality.

* **Hierarchical clustering:** Builds a tree of nested clusters (dendrogram) by either agglomerative (bottom-up, merging closest pairs) or divisive (top-down, splitting clusters) strategies, using linkage criteria such as single, complete, or average linkage to define inter-cluster distance, allowing flexible cluster counts by cutting the dendrogram at a desired level.

* **Optimization criteria:** Clustering algorithms minimize objectives like within-cluster sum of squares (k-means) or maximize separation between clusters; quality metrics include inertia, silhouette coefficient, and the elbow method to select $$k$$, though no ground truth labels exist to validate results definitively.

* **Feature scaling and distance metrics:** Clustering is sensitive to feature scale — standardization or normalization ensures all dimensions contribute equally; alternative distance metrics (Manhattan, cosine similarity, Mahalanobis) adapt to data geometry and domain knowledge.

---


### Lecture 13: Classification

* **Binary classification:** Model learns to assign each input $$x$$ to one of two classes (e.g., positive/negative, spam/not spam) by finding a decision boundary that separates classes in feature space, using algorithms like logistic regression, support vector machines, or neural networks that output class probabilities.

* **Multiclass classification:** Extends binary classification to $$K$$ classes where $$K > 2$$, typically by training $$K-1$$ binary classifiers (one-vs-rest) or using softmax regression to produce a probability distribution over all classes, with training loss minimized via cross-entropy.

* **Evaluation metrics:** Key metrics include accuracy (correct predictions/total), precision (positive predictions that are true), recall (true positives/total positives), F1 score (harmonic mean of precision and recall), and ROC-AUC for probabilistic outputs, with confusion matrices showing true/false positive/negative counts.

* **Overfitting and regularization:** Classifiers can overfit training data by memorizing noise; regularization techniques like L1/L2 penalties, dropout in neural networks, or early stopping prevent this by constraining model complexity and promoting generalization to unseen data.

---

### Lecture 14: Classification and Statistical Sins

* **Statistical significance vs. practical significance:** Statistical significance (p-values) indicates unlikely data under null hypothesis, but practical significance requires assessing effect size and real-world impact; a statistically significant result may be trivial in practice, while non-significant results can be meaningful with large samples.

* **Type I and Type II errors:** Type I error (false positive) rejects a true null hypothesis; Type II error (false negative) fails to reject a false null hypothesis, with power being 1 minus Type II error rate, and trade-offs controlled by significance level $$\alpha$$ and sample size.

* **Confidence intervals:** Provide a range of plausible values for a parameter with a specified confidence level (e.g., 95%), where 95% of intervals from repeated sampling would contain the true parameter value, reflecting sampling variability and estimation uncertainty.

* **Multiple testing problem:** Performing many hypothesis tests inflates the probability of false positives (family-wise error rate), requiring corrections like Bonferroni adjustment or false discovery rate control to maintain error rates across multiple comparisons.

---

### Lecture 15: Statistical Sins and Wrap Up

* **Data dredging:** Excessive searching through data for patterns without proper validation leads to spurious results that appear significant but are likely due to chance, with multiple testing inflating error rates and requiring pre-specified hypotheses or cross-validation.

* **Overfitting consequences:** Models that fit training data too closely capture noise rather than signal, resulting in poor generalization to new data, with high variance models performing poorly on unseen examples despite perfect training accuracy.

* **Model evaluation practices:** Use cross-validation (e.g., k-fold) to estimate generalization error, hold out test sets for final evaluation, and avoid peeking at test results during development to prevent optimistic bias in performance estimates.

* **Learning theory foundations:** Concepts like PAC learning (probably approximately correct) formalize when a model can generalize with high probability given sufficient data, linking model complexity to the VC dimension and sample size requirements for reliable learning.

---

