How to unbias prediction or reduce variance:

Bandit Structured Prediction for Neural Sequence-to-Sequence Learning (https://arxiv.org/pdf/1704.06497.pdf)

The stochastic choice, in our case on inputs and outputs, introduces noise that leads to slower convergence and degrades performance. In the following, we explain how antithetic and additive control variate techniques from Monte Carlo simulation (Ross, 2013) can be used to remedy these problems. The idea of additive control variates is to augment a random variable X whose expectation is 