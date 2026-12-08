# Statistical Hypothesis Testing: Laptop Prices by GPU Brand (NVIDIA vs. Intel)
---

## 1. Research Question & Hypotheses

* **Dataset:** Cleaned Laptop Price Dataset (`1,226` total records across `29` features, deduplicated and outlier-checked). From this dataset, `385` laptops feature dedicated **NVIDIA** GPUs and `674` laptops feature integrated **Intel** graphics (`1,059` laptops combined across the two comparison groups).
* **Research Question:** Is there a statistically significant difference in average retail price (INR) between laptops equipped with dedicated NVIDIA graphics and laptops equipped with integrated Intel graphics?
* **Significance Level ($\alpha$):** $\alpha = 0.05$
* **Null Hypothesis ($H_0$):** There is no difference in the true population mean price between laptops with NVIDIA GPUs and laptops with Intel GPUs ($\mu_{\text{NVIDIA}} = \mu_{\text{Intel}}$).
* **Alternative Hypothesis ($H_1$):** There is a significant difference in the true population mean price between laptops with NVIDIA GPUs and laptops with Intel GPUs ($\mu_{\text{NVIDIA}} \neq \mu_{\text{Intel}}$).

---

## 2. Choice of Statistical Test & Justification

* **Selected Test:** **Welch’s Two-Sample t-Test** (two-tailed, independent samples, unequal variances).
* **Justification:**
  1. **Data Types:** The outcome variable (`Price`) is **continuous**, and the grouping variable (`Gpu` brand: NVIDIA vs. Intel) consists of **two independent categorical groups**.
  2. **Why Welch’s instead of Student’s t-Test:** Student’s t-test assumes both groups share identical variance. Welch’s t-test adjusts the degrees of freedom to remain accurate when group sample sizes ($n = 385$ vs. $n = 674$) and price spreads differ.

---

## 3. Assumption Checks

Before interpreting the t-test, three core assumptions were evaluated on the dataset:

1. **Independence of Observations:** Each row represents a distinct laptop configuration after removing duplicates during data cleaning, satisfying independence.
2. **Normality (Shapiro-Wilk Test):**
   * NVIDIA prices: $p = 1.9234 \times 10^{-17}$ ($p < 0.05$)
   * Intel prices: $p = 7.1329 \times 10^{-14}$ ($p < 0.05$)
   * **Caveat & Resolution:** Both distributions fail strict normality because raw laptop prices are right-skewed (high-end gaming rigs and workstations pull the upper tail). However, because both sample sizes are large ($n_{\text{NVIDIA}} = 385$ and $n_{\text{Intel}} = 674$, well above the standard $n = 30$ threshold), the **Central Limit Theorem (CLT)** guarantees that the sampling distribution of the mean is approximately normal, making the t-test robust against skewness.
3. **Homogeneity of Variance (Levene’s Test):**
   * Levene’s Statistic $= 14.8945$, $p = 1.2058 \times 10^{-4}$ ($p < 0.05$).
   * **Caveat & Resolution:** Because $p < 0.05$, we reject equal variances—NVIDIA laptops exhibit wider price dispersion ($\text{SD} = ₹43,728.40$) than Intel laptops ($\text{SD} = ₹31,271.55$). Running **Welch’s t-test** (`equal_var=False`) directly accounts for this unequal variance.

---

## 4. Results & Statistical Interpretation

| Metric | NVIDIA GPUs | Intel GPUs |
| :--- | :---: | :---: |
| **Sample Size ($n$)** | 385 | 674 |
| **Mean Price (INR)** | ₹79,808.55 | ₹54,436.27 |
| **Standard Deviation (INR)** | ₹43,728.40 | ₹31,271.55 |

* **Mean Price Difference:** $+₹25,372.28$ (NVIDIA higher on average)
* **Welch’s $t$-Statistic:** $t = 10.0155$
* **$p$-Value:** $p = 5.7608 \times 10^{-22}$
* **Effect Size (Cohen’s $d$):** $d = 0.67$

![Laptop Price Distribution: Intel vs. NVIDIA GPUs](gpu_price_comparison.png)

### Formal Statistical Interpretation
At our pre-stated significance level of $\alpha = 0.05$, the resulting $p$-value ($5.7608 \times 10^{-22}$) is far below the $0.05$ threshold. Therefore, **we reject the null hypothesis ($H_0$)** and conclude that there is strong statistically significant evidence of a difference in average price between laptops with NVIDIA GPUs and laptops with Intel GPUs. *(Note: Rejecting $H_0$ does not mean every individual NVIDIA laptop costs more than every Intel laptop, nor does it prove $H_1$ with 100% certainty—it shows that observing a ₹25,372.28 mean gap by random sampling chance alone is virtually impossible.)*

---

## 5. Statistical Significance vs. Practical Significance

* **Statistical Significance:** Confirmed by $p = 5.7608 \times 10^{-22} < 0.05$, establishing that the price gap is real and not random noise.
* **Practical / Business Significance:** With a **Cohen’s $d = 0.67$** (a medium-to-large effect size) and an average difference of **₹25,372.28** (~46.6% higher than the average Intel-graphics laptop), the difference is **highly meaningful in practice**:
  * **For Consumers:** Opting for a dedicated NVIDIA GPU adds roughly ₹25,372 to a laptop budget on average, making integrated Intel graphics the clear cost-effective choice for everyday office or study workloads that do not require 3D rendering or gaming.
  * **For Retailers & Product Teams:** GPU brand acts as a major pricing-tier separator and should be treated as a primary feature in inventory segmentation and price-prediction models.

---

## 6. Plain-English Conclusion

We analyzed 1,059 laptops (385 with NVIDIA graphics and 674 with Intel graphics) to verify whether the higher price tag on NVIDIA-equipped laptops reflects a genuine market pattern rather than a coincidence in our sample. On average, NVIDIA laptops cost **₹79,809** compared to **₹54,436** for Intel laptops—a difference of **₹25,372**. Statistical testing confirms this gap is overwhelmingly real ($t = 10.02, p < 0.0001$) and financially substantial for both everyday buyers budgeting for a device and businesses pricing laptop inventory.

---

## 7. Tools & Libraries Used
* **Python 3** (`pandas`, `numpy`, `scipy.stats`, `matplotlib`)
* **Google Colab** & **GitHub**
