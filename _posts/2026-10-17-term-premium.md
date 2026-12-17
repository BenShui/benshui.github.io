---
layout: post
title: Term Premium
date: 2026-10-17 22:00:00-0700
description: What is term premium? Why there are so many different estimations?
tags: asset-pricing
categories: asset-pricing
---

To analyze what drives the movements of long term yields, researchers always decompose it into two parts: (i) the expected path of short rates (ii) term premium - the compensation for investors holding long term bonds compared to the short term ones. There are infinitely many ways to decompose this. In the literature, researchers always apply (arbitrage free) affine term struture model to decompose the yields.  

From a central bank perspective, this decomposition is super appealing. The question is, does the model really give the measure of expectations that the Fed wants? As Merton (1980) mentioned, risk neutral measure is really easy to be pinned down. 
However, physical measure $\mathbb{P}$ is really a trouble-maker. You can have trillions of data but nowhere close to the true data generating process. To make things easier, most researchers just simply assume the parametric form under both $\mathbb{P}$ and 
$\mathbb{Q}$, and the most common assumption in term structure literature is affine.

Let me use some mathematics to illustrate what are we talking about. Suppose that the interest rate is affine in state variables: $r_t=\delta_0+\delta_1'x_t$. A common assumption[^1] for the dynamics of state variables under $\mathbb{P}$ and $\mathbb{Q}$ is given by the following system:
$$
\begin{aligned}
x_{t+1}&=\mu^{P}+\Phi^{P}x_t+\sigma \varepsilon_{t+1}^{P}\\
x_{t+1}&=\mu^{Q}+\Phi^{Q}x_t+\sigma \varepsilon_{t+1}^{Q}
\end{aligned}$$
where $\varepsilon_{t+1}^{P}|x_t\sim N(0,I)$ under physical measure $\mathbb{P}$. Similarly $\varepsilon_{t+1}^{Q}\sim N(0,I)$ under risk neutral measure $\mathbb{Q}$. Those choices are specified, or we call it assumptions. 
From a bond practitioner's perspective, why should I care about this?


[^1]: Adrian, Tobias, Richard K. Crump, and Emanuel Moench. "Pricing the term structure with linear regressions." Journal of Financial Economics 110, no. 1 (2013): 110-138.