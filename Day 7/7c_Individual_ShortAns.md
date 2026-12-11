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
 machine learning models at this stage.
