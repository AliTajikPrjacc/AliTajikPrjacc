<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v4-hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/v4-hero-light.svg">
  <img src="assets/v4-hero-light.svg" alt="Ali Usman Tajik — Software Engineer, Full-Stack, AI/ML and DevSecOps. I build the product, measure the model, and harden the system it runs on. Open to work, Mardan, Pakistan, COMSATS 2026." width="100%">
</picture>

<div align="center">

**[🌐 Live work — The Paradigm Institute](https://www.theparadigminstituteofficial.com/)** · **[💼 LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa)** · **[✉️ aliktajik@gmail.com](mailto:aliktajik@gmail.com)**

[Experience](#-experience) · [All projects](#-all-projects) · [Toolbox](#-toolbox) · [Education](#-education) · [Contact](#-contact)

</div>

> Every project below is clickable. Every number is measured — accomplished **[X]**, as measured by **[Y]**, by doing **[Z]**.

---

## 💼 Experience

<table>
<tr>
<td width="50%" valign="top">

### Freelance Software Developer
**[The Paradigm Institute](https://www.theparadigminstituteofficial.com/)** · Jun 2026 – Present

Built, deployed and maintain the institute's **live public website** and **student/admin portal** — student records, course management and academic administration, with the database layer behind them. Live in real use today.

`React` `Node.js` `PostgreSQL` `REST APIs`

</td>
<td width="50%" valign="top">

### DevSecOps Trainee
**Inara Technologies, Islamabad** · Sep 2026 – Present

Linux administration, networking, Docker, Kubernetes, security hardening and Prometheus/Grafana monitoring — SSH hardening, NGINX/Apache, Wireshark/tcpdump, Compose and Kubernetes deployments, services, ConfigMaps and Secrets.

`Linux` `Docker` `Kubernetes` `NGINX` `Grafana`

</td>
</tr>
</table>

---

## 🚀 All projects

### 🤖 AI / Machine Learning

<table>
<tr>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/spotter-freight-rate-ml"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-freight-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-freight-light.svg"><img src="assets/v4-freight-light.svg" alt="Freight Rate Prediction — MAE 172.97 to 56.56 dollars, 67 percent error reduction, MAPE 2.51 percent, 12,000 validated predictions" width="100%"></picture></a></td>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/Phishing-Website-Detection-by-Machine-Learning-Techniques"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-phishing-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-phishing-light.svg"><img src="assets/v4-phishing-light.svg" alt="Phishing Website Detection — XGBoost 86.4 percent accuracy, 17 features, six models compared" width="100%"></picture></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/Malware-Detection-ML-DL"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-malware-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-malware-light.svg"><img src="assets/v4-malware-light.svg" alt="Malware Detection — classical ML versus CNN and transfer learning versus LSTM GRU on opcode sequences" width="100%"></picture></a></td>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-nslkdd-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-nslkdd-light.svg"><img src="assets/v4-nslkdd-light.svg" alt="NSL-KDD Intrusion Detection — SMOTE-balanced pipeline, four classifiers, 5-fold cross-validation" width="100%"></picture></a></td>
</tr>
</table>

<details>
<summary><b>How the freight model earned its number</b></summary>

<br>

Accomplished a **67% reduction in prediction error** (clean-October holdout MAE **$172.97 → $56.56**, MAPE **2.51%**), as measured by chronological Jan–Sep train / Oct holdout validation, by tuning a HistGradientBoosting log-target model and removing noise features (`market_index`, `quote_signal`) on ablation evidence. Data-quality work included excluding 669 rate-per-mile outliers from training only, handling 292 negative weights, and median imputation. The pipeline generated scorer-validated predictions for **12,000 loads** plus a 31-day forward rate chart.

</details>

### 🧑‍💻 Full-Stack & DevSecOps

<table>
<tr>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/TrekPal"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-trekpal-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-trekpal-light.svg"><img src="assets/v4-trekpal-light.svg" alt="TrekPal travel ecosystem, team project by Hashim and Ali — six connected applications, React portals, Flutter app, Express API gateway, Prisma PostgreSQL" width="100%"></picture></a></td>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/secure-containerized-web-app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-secure-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-secure-light.svg"><img src="assets/v4-secure-light.svg" alt="Secure Containerized Web App — NGINX, Flask, Redis, fail-closed Docker secrets, cap_drop, healthchecks, Docker Scout scans" width="100%"></picture></a></td>
</tr>
</table>

<details>
<summary><b>Inside TrekPal and the secure stack</b></summary>

<br>

**TrekPal** (team project — Hashim and Ali) is a travel ecosystem of six interconnected applications: a traveller mobile app and web portals for admins, travel agencies, hotel managers and vehicle providers, for bidding, booking and trip management. An npm-workspaces monorepo with a shared UI library and a central Express API gateway handling REST and WebSocket communication, over a 20-model Prisma/PostgreSQL schema.

**Secure Containerized Web App** is a hardened NGINX + Flask/Gunicorn + authenticated Redis stack: fail-closed Docker secrets, frontend/backend network segmentation with an internal backend, `cap_drop: ALL`, no-new-privileges, non-root execution, read-only filesystems, resource limits, healthchecks on all three services, and Docker Scout vulnerability scans filed in the repo.

</details>

### 👁️ Computer Vision

<table>
<tr>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-gesture-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-gesture-light.svg"><img src="assets/v4-gesture-light.svg" alt="Real-Time Gesture Recognition — 83 to 88 percent test accuracy, 21 gestures, live webcam inference" width="100%"></picture></a></td>
<td width="50%"><a href="https://github.com/AliTajikPrjacc/Real-Time-Sign-Language-Recognition"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v4-asl-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v4-asl-light.svg"><img src="assets/v4-asl-light.svg" alt="Sign Language Recognition — ASL A to Z and 0 to 9, MediaPipe hand cropping, CNNs, prediction smoothing" width="100%"></picture></a></td>
</tr>
</table>

<details>
<summary><b>Computer vision details</b></summary>

<br>

**Gesture recognition:** accomplished an improvement from **83% to 88% test accuracy** across 21 gestures, as measured on held-out test data, by fine-tuning a MediaPipe landmark model — with a real-time webcam demo.

**Sign language recognition:** real-time ASL alphabet (A–Z) and digit (0–9) classification combining MediaPipe hand-landmark cropping with TensorFlow/Keras CNNs and prediction smoothing for stable live output.

</details>

---

## 🧰 Toolbox

<details open>
<summary><b>Build — full-stack</b></summary>

<br>

`Python` `TypeScript` `JavaScript` `React` `Node.js` `Express` `Flask` `FastAPI` `Django` `Flutter` `PostgreSQL` `Prisma` `Supabase` `Socket.io` `REST APIs` `Redux` `React Query`

</details>

<details>
<summary><b>Predict — AI/ML & computer vision</b></summary>

<br>

`scikit-learn` `PyTorch` `TensorFlow/Keras` `XGBoost` `Pandas` `NumPy` `OpenCV` `MediaPipe` `HistGradientBoosting` `SMOTE` `model evaluation`

</details>

<details>
<summary><b>Secure & operate — DevSecOps</b></summary>

<br>

`Linux` `Docker` `Docker Compose` `Kubernetes` `NGINX` `Prometheus` `Grafana` `Bash` `SSH hardening` `iptables / ufw` `Wireshark` `tcpdump` `Git` `GitHub Actions`

</details>

CI runs on every project repository above.

---

## 🎓 Education

**BS Software Engineering** — COMSATS University Islamabad, Abbottabad Campus · 2022–2026 · CGPA **3.21/4.00**

Beyond the classroom: Communication Day event organizing team (invited 50+ schools across Abbottabad) and Industrial Experts on Campus invitation team lead.

---

## 📬 Contact

<div align="center">

**Open to junior full-stack, AI/ML and DevOps roles.**

[🌐 Live work](https://www.theparadigminstituteofficial.com/) · [💼 LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) · [✉️ aliktajik@gmail.com](mailto:aliktajik@gmail.com) · Mardan, Pakistan

</div>
