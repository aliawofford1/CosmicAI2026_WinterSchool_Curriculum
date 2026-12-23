## Question 1 | Frequentist vs. Bayesian Statistics

**Suggested time:** 7 minutes

A researcher is investigating whether an astronomical detector is reliable.
A frequentist researcher and a Bayesian researcher analyze the same
observations.

**Prompt:**

Explain how the two researchers would approach estimating the detector’s
reliability differently. Discuss how each approach:

- Interprets probability.
- Incorporates prior information.
- Quantifies uncertainty.

**Response:**


---

## Question 2 | Applying Bayes’ Theorem

**Suggested time:** 10 minutes

An astronomical detector searches for rare stellar events.

- The probability of a stellar event occurring is 0.02 (2%).
- The detector correctly identifies an event 95% of the time when
  an event occurs.
- The detector produces a false positive 5% of the time when
  an event does not occur.

**Understanding the Notation:**

| Symbol | Definition |
|---|---|
| $E$ | A stellar event occurs |
| $\neg E$ | A stellar event does not occur |
| $D$ | A positive detector result |
| $P(E)$ | Prior probability of a stellar event |
| $P(D \mid E)$ | Probability of a positive detection given that an event occurred |
| $P(D \mid \neg E)$ | Probability of a positive detection given that an event did not occur |
| $P(D)$ | Total probability of a positive detection |
| $P(E \mid D)$ | Probability that an event occurred given a positive detection |

Recall Bayes’ theorem:

$$
P(E \mid D) = \frac{P(D \mid E)P(E)}{P(D)}
$$

The total probability of a positive detection is:

$$
P(D) = P(D \mid E)P(E) + P(D \mid \neg E)P(\neg E)
$$

**Prompt:**

1. Calculate the total probability of a positive detection.
2. Using Bayes’ theorem, calculate the probability that a stellar
   event actually occurred given a positive detection.
3. Explain why this probability differs from the detector’s
   95% sensitivity.

Show your calculations.

**Response:**


---

## Question 3 | Prior and Posterior Distributions

**Suggested time:** 10 minutes

A researcher wants to estimate the probability of a coin landing
on heads. The researcher begins with a Beta(1,1) prior distribution,
meaning that the probability of heads is initially modeled using
a uniform distribution between 0 and 1.

After 20 coin flips, the researcher observes 14 heads and 6 tails.

Recall that a Beta distribution is defined by two shape parameters,
$\alpha$ (alpha) and $\beta$ (beta). These parameters are updated
based on the observed number of heads and tails.

**Understanding the Notation:**

| Symbol | Definition |
|---|---|
| $p$ | Probability of flipping heads |
| $\alpha_{\text{prior}}$ | Initial alpha parameter |
| $\beta_{\text{prior}}$ | Initial beta parameter |
| $\alpha_{\text{posterior}}$ | Updated alpha parameter after observing data |
| $\beta_{\text{posterior}}$ | Updated beta parameter after observing data |
| $H$ | Number of observed heads |
| $T$ | Number of observed tails |
| $E[p \mid \text{data}]$ | Posterior mean of the probability of heads |

**Prompt:**

1. Calculate the posterior Beta parameters using the following equations:

$$
\alpha_{\text{posterior}} = \alpha_{\text{prior}} + H
$$

$$
\beta_{\text{posterior}} = \beta_{\text{prior}} + T
$$

2. Using your updated parameters, calculate the posterior mean
   probability of heads:

$$
E[p \mid \text{data}] =
\frac{\alpha_{\text{posterior}}}
{\alpha_{\text{posterior}} + \beta_{\text{posterior}}}
$$

3. Compare the posterior mean with the initial prior mean of 0.5.
   Explain how the observed data changed the researcher’s initial
   belief about the probability of heads.

**Hint:** The vertical bar in $E[p \mid \text{data}]$ means
*given*. This expression represents the expected probability
of heads given the observed data.

**Response:**


---

## Question 4 | Sample Size and Bayesian Uncertainty

**Suggested time:** 10 minutes

Two researchers estimate an astronomical detector’s success
probability. Both researchers begin with a Beta(1,1) prior
distribution but collect different numbers of observations.

| Researcher | Successes | Failures | Total Observations |
|---|---:|---:|---:|
| Researcher A | 7 | 3 | 10 |
| Researcher B | 70 | 30 | 100 |

Recall that the posterior Beta parameters can be calculated as:

$$
\alpha_{\text{posterior}} =
\alpha_{\text{prior}} + S
$$

$$
\beta_{\text{posterior}} =
\beta_{\text{prior}} + F
$$

where:

- $S$ is the number of observed successes.
- $F$ is the number of observed failures.

The posterior mean is calculated as:

$$
E[p \mid \text{data}] =
\frac{\alpha_{\text{posterior}}}
{\alpha_{\text{posterior}} + \beta_{\text{posterior}}}
$$

Recall that a 95% credible interval represents a range of values
within which the unknown parameter has a 95% posterior probability
of lying, given the observed data, prior, and model assumptions.

A narrower credible interval indicates greater precision,
while a wider credible interval indicates greater uncertainty.

**Prompt:**

1. Calculate the posterior Beta parameters for each researcher.
2. Calculate the posterior mean for each researcher.
3. Although both researchers observed a 70% success rate, explain
   why their posterior distributions have different uncertainty.
4. Which researcher would you expect to have a narrower 95%
   credible interval? Explain why.

**Response:**


---

## Question 5 | Bayesian Statistics and Machine Learning

**Suggested time:** 8 minutes

Machine learning models use observed data to learn patterns and
make predictions. However, scientific observations are often
limited, noisy, or incomplete, which can introduce uncertainty
into these predictions.

Bayesian approaches to machine learning allow researchers to
make predictions while also quantifying the uncertainty
associated with those predictions.

**Prompt:**

1. Explain why understanding uncertainty in machine learning
   predictions is important in scientific research.
2. Provide one astronomical or other scientific application
   in which quantifying predictive uncertainty would be valuable.
3. Explain how understanding this uncertainty could help a
   researcher make a more informed scientific decision.

**Response:**


---

# Solutions Key

**Instructor Note:** Use these as model responses. Equivalent
explanations and correctly reasoned calculations should receive
credit.

---

## Question 1 | Frequentist vs. Bayesian Statistics

### Frequentist Interpretation

A frequentist treats the detector’s unknown long-run success
probability as a fixed parameter and uses repeated-sampling
methods to estimate it, for example, with a sample proportion
and confidence interval.

The frequentist approach interprets probability in terms of
long-run relative frequencies and does not assign a posterior
probability distribution to the fixed parameter.

Although previous observations can be incorporated into a
frequentist analysis, prior information is not represented
through a Bayesian prior probability distribution.

### Bayesian Interpretation

A Bayesian represents uncertainty about the detector’s success
probability using a prior distribution, combines it with the
likelihood of the observations, and obtains a posterior distribution.

Posterior probabilities and credible intervals quantify parameter
uncertainty conditional on the model, prior, and observed data.

### Scientific Interpretation

Prior information might come from earlier detector calibrations.
The posterior updates that information with new observations.

Both approaches use observed data; the key distinction is how
uncertainty about the parameter is expressed.

---

## Question 2 | Applying Bayes’ Theorem

### Step 1: Identify the Given Probabilities

The prior probability of a stellar event is:

$$
P(E) = 0.02
$$

The probability that a stellar event does not occur is:

$$
P(\neg E) = 1 - 0.02 = 0.98
$$

The detector’s sensitivity is:

$$
P(D \mid E) = 0.95
$$

The false-positive rate is:

$$
P(D \mid \neg E) = 0.05
$$

### Step 2: Calculate the Total Probability of a Positive Detection

$$
P(D) = P(D \mid E)P(E) + P(D \mid \neg E)P(\neg E)
$$

$$
P(D) = (0.95 \times 0.02) + (0.05 \times 0.98)
$$

$$
P(D) = 0.019 + 0.049 = 0.068
$$

### Step 3: Apply Bayes’ Theorem

$$
P(E \mid D) = \frac{P(D \mid E)P(E)}{P(D)}
$$

$$
P(E \mid D) = \frac{0.95 \times 0.02}{0.068}
$$

$$
P(E \mid D) = \frac{0.019}{0.068}
$$

$$
P(E \mid D) \approx 0.2794
$$

**Final Answer:** The probability that a stellar event actually
occurred given a positive detection is approximately **27.94%**.

### Interpretation

The posterior probability is much lower than 95% because stellar
events are rare. False positives among the many non-events
are expected to outnumber true positives.

The detector’s sensitivity, $P(D \mid E)$, is not the same as
the probability that an event occurred given a positive detection,
$P(E \mid D)$.

This example demonstrates why prior probabilities are important
when interpreting observational results.

---

## Question 3 | Prior and Posterior Distributions

### Step 1: Identify the Prior Parameters and Observations

The prior distribution is:

$$
p \sim \text{Beta}(1,1)
$$

Therefore:

- $\alpha_{\text{prior}} = 1$
- $\beta_{\text{prior}} = 1$
- $H = 14$
- $T = 6$

### Step 2: Calculate the Posterior Parameters

$$
\alpha_{\text{posterior}} =
\alpha_{\text{prior}} + H
$$

$$
\alpha_{\text{posterior}} = 1 + 14 = 15
$$

$$
\beta_{\text{posterior}} =
\beta_{\text{prior}} + T
$$

$$
\beta_{\text{posterior}} = 1 + 6 = 7
$$

The resulting posterior distribution is:

$$
p \mid \text{data} \sim \text{Beta}(15,7)
$$

### Step 3: Calculate the Posterior Mean

$$
E[p \mid \text{data}] =
\frac{\alpha_{\text{posterior}}}
{\alpha_{\text{posterior}} + \beta_{\text{posterior}}}
$$

$$
E[p \mid \text{data}] =
\frac{15}{15+7}
$$

$$
E[p \mid \text{data}] =
\frac{15}{22} \approx 0.6818
$$

**Final Answer:** The posterior distribution is Beta(15,7),
with a posterior mean probability of heads of approximately
**68.18%**.

### Interpretation

The initial Beta(1,1) prior is uniform between 0 and 1,
with a prior mean of 0.5.

The observed sample proportion is:

$$
\frac{14}{20} = 0.70
$$

After observing the data, the posterior distribution shifts
from a uniform prior to a distribution favoring probabilities
near 0.7.

The posterior mean is slightly pulled toward the prior mean
of 0.5 because the posterior combines both prior information
and observed data.

The posterior distribution is also more concentrated than
the prior distribution, indicating reduced uncertainty about
the probability of heads.

**Key Takeaway:** Bayesian inference allows us to update our
initial beliefs as new observations become available.

---

## Question 4 | Sample Size and Bayesian Uncertainty

### Researcher A

Researcher A observes 7 successes and 3 failures.

The posterior parameters are:

$$
\alpha_{\text{posterior}} = 1 + 7 = 8
$$

$$
\beta_{\text{posterior}} = 1 + 3 = 4
$$

The posterior distribution is:

$$
p_A \mid \text{data} \sim \text{Beta}(8,4)
$$

The posterior mean is:

$$
E[p_A \mid \text{data}] =
\frac{8}{8+4}
$$

$$
E[p_A \mid \text{data}] =
\frac{8}{12} \approx 0.6667
$$

### Researcher B

Researcher B observes 70 successes and 30 failures.

The posterior parameters are:

$$
\alpha_{\text{posterior}} = 1 + 70 = 71
$$

$$
\beta_{\text{posterior}} = 1 + 30 = 31
$$

The posterior distribution is:

$$
p_B \mid \text{data} \sim \text{Beta}(71,31)
$$

The posterior mean is:

$$
E[p_B \mid \text{data}] =
\frac{71}{71+31}
$$

$$
E[p_B \mid \text{data}] =
\frac{71}{102} \approx 0.6961
$$

### Summary of Results

| Statistic | Researcher A | Researcher B |
|---|---:|---:|
| Total Observations | 10 | 100 |
| Observed Success Rate | 70% | 70% |
| Prior Distribution | Beta(1,1) | Beta(1,1) |
| Posterior Distribution | Beta(8,4) | Beta(71,31) |
| Posterior Mean | 66.67% | 69.61% |
| Posterior Uncertainty | Higher | Lower |
| Expected Credible Interval | Wider | Narrower |

### Interpretation

Although both researchers observed a 70% success rate,
their posterior means are not identical because the common
Beta(1,1) prior has a greater relative influence on the
smaller sample.

Researcher B has a more concentrated posterior distribution
and therefore a more precise estimate. The 100 observations
provide more information than the 10 observations collected
by Researcher A.

Researcher B would also have a narrower 95% credible interval,
reflecting reduced uncertainty about the detector’s true
success probability.

### Additional Explanation: Posterior Variance

The variance of a Beta distribution is:

$$
\text{Var}(p) =
\frac{\alpha\beta}
{(\alpha+\beta)^2(\alpha+\beta+1)}
$$

For Researcher A:

$$
\text{Var}(p_A) =
\frac{8 \times 4}{(8+4)^2(8+4+1)}
$$

$$
\text{Var}(p_A) \approx 0.01709
$$

For Researcher B:

$$
\text{Var}(p_B) =
\frac{71 \times 31}{(71+31)^2(71+31+1)}
$$

$$
\text{Var}(p_B) \approx 0.00205
$$

Researcher B has a smaller posterior variance, confirming
that their estimate has less uncertainty.

**Key Takeaway:** Increasing the number of observations
generally reduces posterior uncertainty and decreases the
relative influence of the prior distribution in this model.

**Instructor Note:** Students are not required to calculate
the posterior variance or the numerical credible interval
boundaries. These calculations are provided as additional
explanation.

---

## Question 5 | Bayesian Statistics and Machine Learning

### Importance of Predictive Uncertainty

Machine learning models make predictions based on patterns
learned from observed data. However, predictions may be uncertain
when the available data are limited, noisy, or incomplete.

Bayesian approaches allow researchers to quantify uncertainty
by combining prior information and observed data to obtain
posterior probability distributions. These distributions can
then be used to inform predictions and quantify their uncertainty.

Understanding predictive uncertainty helps researchers evaluate
the reliability of predictions and avoid drawing overly
confident scientific conclusions.

### Example: Exoplanet Detection

A machine learning model may be used to identify potential
exoplanets from observations of changes in stellar brightness.

However, observational noise or limited measurements may make
it difficult to determine whether a detected signal is caused
by an exoplanet or another phenomenon.

Quantifying predictive uncertainty can help researchers
identify uncertain detections that require additional
observations before confirming the presence of an exoplanet.

### Scientific Decision-Making

Understanding predictive uncertainty can help researchers:

- Identify predictions that require further investigation.
- Determine when additional observations are needed.
- Prioritize limited observational or computational resources.
- Evaluate the reliability of scientific predictions.
- Avoid overstating the certainty of scientific conclusions.

For example, a researcher may prioritize a potential exoplanet
candidate for follow-up observations when the model indicates
that the available evidence is insufficient to make a confident
prediction.

**Key Takeaway:** Bayesian approaches to machine learning
can help researchers understand not only what a model predicts
but also how uncertain those predictions are.

**Instructor Note:** Accept other well-reasoned scientific
applications, including galaxy classification, stellar event
detection, climate projections, and medical diagnostics.

Students are not expected to understand the internal architecture
or parameters of machine learning models at this stage.
