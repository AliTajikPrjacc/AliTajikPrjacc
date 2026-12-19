<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/masthead-light.svg">
  <img src="assets/masthead-light.svg" alt="Ali Tajik. Full-stack, AI/ML, DevSecOps. I build the product, measure the model, and harden the system it runs on. Mardan, Pakistan, 2026." width="100%">
</picture>

`SOFTWARE ENGINEER` — BS Software Engineering, COMSATS University Islamabad, Abbottabad Campus, 2022–2026. Freelance developer at The Paradigm Institute. DevSecOps Trainee at Inara Technologies.

[Live work](https://www.theparadigminstituteofficial.com/) · [LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) · [aliktajik@gmail.com](mailto:aliktajik@gmail.com)

---

### Contents

| № | Section | Page |
|---|---|---|
| 01 | [Selected work](#01--selected-work) | eight repositories, three disciplines |
| 02 | [Practice](#02--practice) | what I do, and where the evidence is |
| 03 | [Index of tools](#03--index-of-tools) | the stack, without the badge wall |
| 04 | [Colophon](#04--colophon) | how this page is made |

---

## 01 — Selected work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fig-freight-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/fig-freight-light.svg">
  <img src="assets/fig-freight-light.svg" alt="Figure 1. Freight rate model: baseline mean absolute error 172.97 dollars reduced to 56.56 dollars, a 67 percent reduction, MAPE 2.51 percent, 12,000 predictions, measured on a chronological October holdout." width="100%">
</picture>

**01.1 [Freight Rate Prediction](https://github.com/AliTajikPrjacc/spotter-freight-rate-ml)** — *Python, scikit-learn*
Accomplished a 67% reduction in prediction error (MAE $172.97 → $56.56, MAPE 2.51%), as measured by a chronological January–September train / October holdout split, by tuning a HistGradientBoosting model and removing noise features on ablation evidence. The pipeline produced 12,000 validated predictions and a 31-day forward rate chart.

**01.2 [TrekPal](https://github.com/AliTajikPrjacc/TrekPal)** — *React, Flutter, Node.js, PostgreSQL* · team project, Hashim and Ali
A travel ecosystem of six connected applications: four React portals, a Flutter app, an Express/TypeScript API gateway, a 20-model Prisma/PostgreSQL schema, Socket.io throughout.

**01.3 [Secure Containerized Web App](https://github.com/AliTajikPrjacc/secure-containerized-web-app)** — *Docker, NGINX, Flask, Redis*
A hardened three-service stack: fail-closed Docker secrets, network segmentation, `cap_drop: ALL`, read-only filesystems, resource limits, healthchecks on every service, Docker Scout image scans filed in the repository.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fig-results-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/fig-results-light.svg">
  <img src="assets/fig-results-light.svg" alt="Figure 2. Measured results: gesture recognition accuracy improved from 83 to 88 percent across 21 classes; phishing detection XGBoost accuracy 86.4 percent. Both on held-out test sets." width="100%">
</picture>

| № | Project | Discipline | Result |
|---|---|---|---|
| 01.4 | [Real-Time Gesture Recognition](https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe) | Computer vision | 83% → **88%**, 21 gestures, live webcam inference |
| 01.5 | [Phishing Website Detection](https://github.com/AliTajikPrjacc/Phishing-Website-Detection-by-Machine-Learning-Techniques) | Security ML | XGBoost **86.4%**, 17 URL features, six models compared [^1] |
| 01.6 | [Malware Detection](https://github.com/AliTajikPrjacc/Malware-Detection-ML-DL) | Security ML | Classical ML vs. CNN/transfer learning vs. LSTM/GRU on opcodes |
| 01.7 | [NSL-KDD Intrusion Detection](https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection) | Security ML | SMOTE-balanced pipeline, four classifiers, 5-fold cross-validation |
| 01.8 | [Sign Language Recognition](https://github.com/AliTajikPrjacc/Real-Time-Sign-Language-Recognition) | Computer vision | ASL A–Z and 0–9, MediaPipe hand cropping, CNNs, smoothing |

[^1]: Adaptation of an open project; the original is credited in the repository.

---

## 02 — Practice

**Build.** React/TypeScript, Node.js/Express, PostgreSQL/Prisma. At [The Paradigm Institute](https://www.theparadigminstituteofficial.com/) I built, deployed and still maintain the public website and the student/admin portal behind it. It is live, and people use it.

**Predict.** Python, scikit-learn, PyTorch, TensorFlow/Keras, OpenCV/MediaPipe. Security ML and real-time computer vision. Where time matters, validation is chronological — a model that has seen the future has measured nothing.

**Secure.** DevSecOps Trainee at Inara Technologies: Linux, Docker, Kubernetes, NGINX, Prometheus/Grafana, hardening. The public container stack above is the evidence, not the claim.

> Accomplished [X], as measured by [Y], by doing [Z]. Every number on this page follows that form, or it is not on this page.

---

## 03 — Index of tools

| | |
|---|---|
| **Build** | Python · TypeScript · JavaScript · React · Node.js · Express · Flask · FastAPI · Django · Flutter · PostgreSQL · Prisma · Supabase · Socket.io |
| **Predict** | scikit-learn · PyTorch · TensorFlow/Keras · XGBoost · Pandas · NumPy · OpenCV · MediaPipe |
| **Secure & operate** | Linux · Docker · Docker Compose · Kubernetes · NGINX · Prometheus · Grafana · Bash · Git |

---

## 04 — Colophon

Set in Helvetica and Courier. Two colours: ink and signal red, on paper or near-black depending on your theme. Figures are drawn from the repositories they describe and committed as SVG — no stats services, no badge walls, nothing that breaks when a third party goes down. CI runs on every project repository.

`OPEN TO JUNIOR FULL-STACK, AI/ML AND DEVOPS ROLES`

[aliktajik@gmail.com](mailto:aliktajik@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) · [Live work](https://www.theparadigminstituteofficial.com/) · Mardan, Pakistan
