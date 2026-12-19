# Choice Engineering Competition Analysis

Data and analysis code for the Choice Engineering Competition.

## Update & Bug Fix Notice

[Shir Holtzman](https://github.com/ShirHolzman/) discovered a bugs in the CATIE trial-level likelihood code, which is documented in detail in the [`CATIE` directory](https://github.com/ohaddan/competition_analysis/tree/main/CATIE) and resolved in commit [`a1f47d4`](https://github.com/ohaddan/competition_analysis/commit/a1f47d401d5efacae5cc48dfd9b28810be781592).

### Summary of Impact
These fixes update CATIE's trial-level likelihood evaluation without affecting the generative simulator, schedule optimization, or bias-prediction results. The model rankings and main conclusions of the paper remain unchanged: CATIE stays the top-performing model on $E[p]$, while models 10 and 6 continue to outperform it on $E[\log p]$.

| CATIE | $E[p]$ | $E[\log p]$ |
| :--- | :---: | :---: |
| **Published** (Fig. 4, Tables S1–S2) | 0.619 | −0.678 |
| **Corrected** | 0.6295 | −0.6654 |

### Corrected Figure 4
![Corrected Figure 4](figure_4_corrected.png)
