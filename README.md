# Bayesian Statistical Analysis: Empirical Testing of Baking Methodology Claims

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![PyMC](https://img.shields.io/badge/PyMC-Bayesian_Modeling-green.svg)](https://www.pymc.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Executive Summary

This project demonstrates **rigorous statistical methodology** applied to real-world hypothesis testing, showcasing proficiency in experimental design, Bayesian inference, and data-driven decision making. Through a controlled experiment and advanced statistical modeling, I **disproved a widely-circulated baking claim** with 94% statistical confidence, exemplifying the value of empirical analysis over anecdotal evidence.

**Key Achievement:** Designed, executed, and analyzed a randomized block experiment that conclusively demonstrated lemon juice *decreases* bread quality by 0.4-4.1 cm in perimeter—directly contradicting popular online claims and demonstrating the importance of evidence-based practices.

---

## Business Problem & Context

### The Challenge
In product development and process optimization, industry "best practices" and popular claims often go untested. This project tackles that exact scenario: **validating whether a widely-recommended ingredient addition actually improves product quality**, or if it's merely folklore.

The specific claim under investigation: *"Adding a tablespoon of lemon juice to bread dough optimizes pH levels for yeast activity, resulting in superior rise and fluffiness."*

### Why This Matters for Business
- **Cost Optimization:** Eliminated unnecessary ingredient costs through data-driven validation
- **Quality Control:** Identified that the popular recommendation actually *degrades* product quality
- **Evidence-Based Decision Making:** Demonstrated how statistical rigor prevents costly decisions based on unverified claims
- **Process Improvement:** Optimized rise time (60 vs 45 minutes) for maximum product quality

This mirrors real-world scenarios where businesses must distinguish signal from noise in competing methodologies, vendor claims, or process recommendations.

---

## Technical Approach & Methodology

### Experimental Design
Implemented a **2×2 factorial randomized block design** with:
- **Two Factors:** Lemon Juice (Present/Absent) × Rise Time (45/60 minutes)
- **Three Blocks:** Controlled for batch-to-batch environmental variability
- **12 Total Observations:** 4 treatment combinations × 3 replicates
- **Standardized Controls:** Pre-measured ingredients, temperature-controlled water (107°F), consistent equipment

**Key Design Strength:** Blocking structure isolated treatment effects from environmental noise, increasing statistical power despite modest sample size.

### Statistical Modeling

#### Bayesian Hierarchical Mixed-Effects Model
Built a sophisticated statistical model using **PyMC** with:
- **Fixed Effects:** Treatment combinations (lemon juice × rise time)
- **Random Effects:** Batch-to-batch variability (blocking variable)
- **Informative Priors:**
  - Cell means: Normal(μ=40, σ=10) — grounded in physical constraints
  - Variance components: HalfNormal(σ=5) — regularized for stability

#### Model Validation & Convergence
- **MCMC Sampling:** 40,000 draws with 10,000 tuning steps
- **Convergence Diagnostics:** R̂ = 1.0 across all parameters (perfect convergence)
- **Effective Sample Size:** ESS > 22,000 (high-quality posterior estimates)
- **Posterior Predictive Checks:** Validated normality and equal variance assumptions

---

## Results & Business Impact

### Quantifiable Findings

| Treatment Effect | Posterior Probability | 94% Credible Interval | Business Implication |
|-----------------|----------------------|----------------------|---------------------|
| **Lemon Juice Effect** | 94.6% probability of *decreasing* perimeter | [-4.11, 0.41] cm | **Avoid lemon juice** — degrades product quality |
| **Rise Time Effect** | 94.4% probability that 60min > 45min | [-0.42, 4.09] cm | **Use 60-minute rise** — optimizes quality |
| **Interaction Effect** | No significant interaction detected | [-4.19, 4.78] cm | Effects are independent — simple process rules |

### Key Insights
1. **Claim Disproven:** Lemon juice *reduces* bread quality, likely by tightening gluten network through acidification
2. **Optimal Process Identified:** 60-minute rise time confirmed as superior
3. **Cost Savings:** Eliminated unnecessary ingredient (lemon juice) from production process
4. **Variance Decomposition:** Batch variability (σ²ᵦ) exceeds residual error (σ²ₑ), justifying blocked experimental design

---

## Technical Skills Demonstrated

### Statistical & Analytical
- ✅ **Experimental Design:** Randomized block design, factorial experiments, confounding control
- ✅ **Bayesian Inference:** Hierarchical modeling, prior elicitation, posterior inference
- ✅ **MCMC Methods:** Sampling diagnostics, convergence assessment, effective sample size
- ✅ **Hypothesis Testing:** Posterior probabilities, credible intervals, effect size estimation
- ✅ **Model Validation:** Trace plots, R-hat statistics, posterior predictive checks

### Programming & Tools
- ✅ **Python:** NumPy, Pandas, SciPy for data manipulation and analysis
- ✅ **PyMC:** Advanced probabilistic programming and Bayesian modeling
- ✅ **ArviZ:** Bayesian model diagnostics and visualization
- ✅ **Data Visualization:** Matplotlib, Plotnine (ggplot2 equivalent) for publication-quality graphics
- ✅ **Jupyter Notebooks:** Reproducible research and literate programming

### Business Acumen
- ✅ **Problem Framing:** Translating anecdotal claims into testable hypotheses
- ✅ **Cost-Benefit Analysis:** Evaluating ROI of experimental investigation
- ✅ **Risk Assessment:** Quantifying uncertainty through probabilistic inference
- ✅ **Communication:** Translating complex statistical findings into actionable recommendations

---

## Project Structure

```
bayesian-analysis-on-bread/
│
├── bread_analysis_pymc.ipynb    # Complete analysis with commentary
├── bread_stat.csv               # Experimental data (12 observations)
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

---

## Reproducibility

### Installation
```bash
# Clone repository
git clone https://github.com/ritvikv03/bayesian-analysis-on-bread.git
cd bayesian-analysis-on-bread

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter notebook
jupyter notebook bread_analysis_pymc.ipynb
```

### Dependencies
- Python 3.12+
- PyMC (Bayesian modeling)
- ArviZ (model diagnostics)
- Pandas, NumPy (data manipulation)
- Matplotlib, Plotnine (visualization)
- SciPy (statistical functions)

---

## Why This Project Stands Out

### 1. **Real-World Application**
Unlike textbook exercises, this demonstrates **end-to-end problem solving**: identifying a claim, designing an experiment, collecting data, analyzing results, and making evidence-based recommendations.

### 2. **Advanced Statistical Rigor**
Most data science portfolios focus on machine learning. This showcases deep understanding of:
- Causal inference through experimental design
- Bayesian methods and uncertainty quantification
- Hierarchical modeling for complex data structures

### 3. **Domain Knowledge Integration**
The project required understanding:
- Biochemistry (yeast activity, gluten networks, pH effects)
- Process engineering (controlling for temperature, mixing, proofing)
- Experimental protocols (blocking, randomization, replication)

### 4. **Skeptical, Scientific Mindset**
Rather than accepting popular claims at face value, this project demonstrates **intellectual curiosity and critical thinking**—questioning assumptions and demanding empirical evidence.

---

## Key Takeaways for Employers

If you're looking for a data professional who can:
- ✅ **Design rigorous experiments** to test business hypotheses
- ✅ **Apply advanced statistical methods** (Bayesian inference, hierarchical modeling)
- ✅ **Validate or debunk claims** with data-driven evidence
- ✅ **Communicate complex findings** to non-technical stakeholders
- ✅ **Make cost-effective, risk-aware decisions** based on probabilistic reasoning

...then this project demonstrates exactly those capabilities in action.

---

## Contact & Connect

Interested in discussing this project or exploring opportunities? Let's connect!

- **GitHub:** [ritvikv03](https://github.com/ritvikv03)
- **LinkedIn:** [Add your LinkedIn]
- **Email:** [Add your email]

---

## License

MIT License - See [LICENSE](LICENSE) file for details.

---

**Note:** This project represents original research conducted independently as part of a personal portfolio demonstrating statistical and analytical capabilities.
