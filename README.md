### Hi, I'm Silvio Raso

PhD student at the **University of Calabria** · MSc in Computer Engineering (University of Calabria)

[LinkedIn](https://www.linkedin.com/in/silvio-raso-4aa496339) · [silvio.raso@dimes.unical.it](mailto:silvio.raso@dimes.unical.it)

---

#### Selected projects
MSc coursework, re-run end to end for this portfolio. Each repository documents what was verified, and what was found and fixed along the way.

**Machine learning & deep learning**

| Project | What it is | Stack |
|---|---|---|
| [conditional-ddpm](https://github.com/codingsr-01/conditional-ddpm) | Diffusion model that generates 64×64 faces with 5 controllable attributes (U-Net + self-attention, classifier-free guidance, EMA) | PyTorch |
| [negative-learning-anomaly-detection](https://github.com/codingsr-01/negative-learning-anomaly-detection) | Autoencoders trained to *fail* on the few known anomalies (Negative Learning), with a 450-run study on Fashion-MNIST | TensorFlow / Keras |
| [covid-mortality-classifier](https://github.com/codingsr-01/covid-mortality-classifier) | 15+ classifiers on 1M COVID-19 patient records, **plus an audit of the evaluation**: target leakage and resampling before the split took F1 from 0.94 to 0.54 at the real prevalence (ROC-AUC 0.96) | scikit-learn, XGBoost |

**Big data & distributed systems**

| Project | What it is | Stack |
|---|---|---|
| [harvey-tweets-spark](https://github.com/codingsr-01/harvey-tweets-spark) | Analytics and an interactive dashboard on ~3M Hurricane Harvey tweets (sentiment, AIDR crisis labels, MLlib), with target leakage found and removed | PySpark, Streamlit |
| [p2p-file-sharing](https://github.com/codingsr-01/p2p-file-sharing) | Peer-to-peer file sharing with an index server over raw sockets and threads; Docker Compose network; byte-level download corruption fixed | Java, Docker |

**High-performance computing**

| Project | What it is | Stack |
|---|---|---|
| [fish-school-search-simd](https://github.com/codingsr-01/fish-school-search-simd) | Fish School Search with 16 hand-written SIMD kernels: **8–10× faster** than plain C | C, x86 assembly (SSE/AVX), OpenMP |

**AI for games**

| Project | What it is | Stack |
|---|---|---|
| [hadron-negascout-player](https://github.com/codingsr-01/hadron-negascout-player) | Hadron player with iterative-deepening NegaScout and a parity heuristic, plus a local referee for the tournament protocol | Java, Python |

---

**Tools:** Python · PyTorch · TensorFlow/Keras · scikit-learn · PySpark · Java · C · x86 SIMD assembly · OpenMP · Docker · Git
