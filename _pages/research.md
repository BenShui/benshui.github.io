---
layout: page
permalink: /research/
title: Research
description: Selected Research
nav: true
nav_order: 1
redirect_to: /#research
_styles: >
  .entry { margin-bottom: 1.1rem; font-size: 0.94rem; line-height: 1.4; }
  .entry p { margin: 0 0 0.2rem; }
  .entry p:first-child { font-size: 1rem; }
  .entry b { font-weight: 500; }
  .entry .slidingDiv { display: none; margin: 0.3rem 0 0.4rem; text-align: justify; }
---

<p style="margin-top: 13px; font-size: 20px;"><b>Working Papers</b></p>

<div class="entry">
  <p><b><a href="/files/paper/LA_log_normal_v6.pdf">Rational Risk Seeking</a></b>, with Jun Liu and Kai Li</p>
  <p>
    <a href="" class="show_hide">Abstract <b>+</b></a>
    <!-- &nbsp;|&nbsp; <a href="/files/Slides/YOUR_SLIDES.pdf">Slides</a> -->
    <!-- &nbsp;|&nbsp; <a href="https://github.com/BenShui/YOUR_REPO">Code</a> -->
  </p>
  <div class="slidingDiv">
    People are risk-seeking in certain situations, though they are normally risk-averse. The loss aversion utility function provides such an example. Risk seeking is largely
      understudied, probably because it usually does not allow optimal choices and are not
      tractable. In this paper, we study the implications when risk seeking is incorporated
      into the agent’s preferences. We show that risk seeking dramatically alters the agent’s
      behaviors in stressed scenarios. It is optimal to take large long or short positions and
      shun positions involving moderate levels of risk. The agent can swing between sizable
      long and short positions with minor changes in market conditions. The agent may short
      an asset with a positive risk premium. These behaviors are consistent with findings in
      experimental and market settings but cannot be explained by risk-averse preferences.
  </div>
</div>

<div class="entry">
  <p><b>Estimating Dynamic Asset Pricing Models: Term Structure Models</b>, with Jun Liu and Kai Li</p>
  <p>
    <a href="" class="show_hide">Abstract <b>+</b></a>
    &nbsp;|&nbsp; <a href="/files/Slides/EDAPM_Slides_1202.pdf">Slides</a>
  </p>
  <div class="slidingDiv">
    We develop a methodology that estimates dynamic asset pricing models with latent state variables by regressing the cross-section of excess returns on model-implied factor loadings. The methodology relaxes the exponential-affine stochastic discount factor that ties the physical dynamics to the risk-neutral dynamics: over a discrete time interval, both the conditional mean and the conditional variance of the state variables can differ between the two measures. The physical dynamics can therefore be specified and tested after the state variables are extracted. We apply the methodology to U.S. Treasury securities. The model prices yields and excess returns accurately, while the conditional volatility is measured by the realized covariance of the daily factors and risk premia are modeled flexibly. This alleviates the conventional trade-off between fitting the cross-section of yields and fitting their volatility. We document that the volatility that yields do not span affects bond risk premium, and that the relative contributions of expected short rates and term premia to yield volatility vary substantially over time.
  </div>
</div>


<p style="margin-top: 13px; font-size: 20px;"><b>Research In Progress</b></p>

- **The Macroeconomic Announcement Return Cycles** (with Fabrizio Ghezzi)
  - Presentation: 
- **Mortgage Rates and Monetary Policy**

<script>
  document.querySelectorAll(".show_hide").forEach(function (link) {
    link.setAttribute("aria-expanded", "false");
    link.addEventListener("click", function (event) {
      event.preventDefault();
      var abstract = link.closest(".entry").querySelector(".slidingDiv");
      var open = abstract.style.display !== "block";
      abstract.style.display = open ? "block" : "none";
      link.innerHTML = open ? "Abstract <b>\u00d7</b>" : "Abstract <b>+</b>";
      link.setAttribute("aria-expanded", open);
    });
  });
</script>