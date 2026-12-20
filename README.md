<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v7-hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/v7-hero-light.svg">
  <img src="assets/v7-hero-light.svg" alt="Ali Usman Tajik, software engineer in Mardan, Pakistan, COMSATS 2026, open to work. I build the product, measure the model, and harden the system it runs on. Full-stack, AI/ML and DevSecOps. Eight projects, one live platform, every number measured." width="1200" height="420">
</picture>

[Live work](https://www.theparadigminstituteofficial.com/) &nbsp; [LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) &nbsp; [aliktajik@gmail.com](mailto:aliktajik@gmail.com) &nbsp; [Experience](#experience) &nbsp; [Projects](#projects) &nbsp; [Toolbox](#toolbox) &nbsp; [Education](#education)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-marquee-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-marquee-light.svg"><img src="assets/v7-marquee-light.svg" alt="Scrolling index of work: freight ML, TrekPal, secure containers, phishing detection, gesture recognition, intrusion detection, malware ML, sign language and a live platform" width="1200" height="64"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-ticker-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-ticker-light.svg"><img src="assets/v7-ticker-light.svg" alt="Measured results: 67 percent freight error reduction, 12,000 predictions, 86.4 percent phishing accuracy, 88 percent gesture accuracy" width="1200" height="160"></picture>

## Experience

**Freelance Software Developer — [The Paradigm Institute](https://www.theparadigminstituteofficial.com/)** · Jun 2026 – Present

Built, deployed and maintain the institute's live public website and student/admin portal: student records, course management and academic administration, with the database layer behind them. In real use today. React, Node.js, PostgreSQL, REST APIs.

**DevSecOps Trainee — Inara Technologies, Islamabad** · Sep 2026 – Present

Linux administration, networking, Docker, Kubernetes, security hardening and Prometheus/Grafana monitoring. SSH hardening, NGINX/Apache, Wireshark/tcpdump, Compose and Kubernetes deployments, services, ConfigMaps and Secrets.

## Projects

<table>
<tr>
<td width="63%" valign="top"><a href="https://github.com/AliTajikPrjacc/spotter-freight-rate-ml"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-freight-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-freight-light.svg"><img src="assets/v7-freight-light.svg" alt="Freight Rate Prediction chart: baseline MAE 172.97 dollars against model MAE 56.56 dollars, 67 percent error reduction, MAPE 2.51 percent, 12,000 validated predictions" width="760" height="380"></picture></a></td>
<td width="37%" valign="top">

Accomplished a **67% reduction in prediction error**, as measured by chronological Jan–Sep train / Oct holdout validation (clean-October MAE **$172.97 to $56.56**, MAPE **2.51%**), by tuning a HistGradientBoosting log-target model and removing noise features on ablation evidence.

Handled 669 rate-per-mile outliers (training only), 292 negative weights and median imputation. Generated scorer-validated predictions for **12,000 loads** plus a 31-day forward rate chart.

[Repository](https://github.com/AliTajikPrjacc/spotter-freight-rate-ml)

</td>
</tr>
</table>

<a href="https://github.com/AliTajikPrjacc/TrekPal"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-trekpal-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-trekpal-light.svg"><img src="assets/v7-trekpal-light.svg" alt="TrekPal travel ecosystem, team project built by Ali Usman Tajik and Hashim: traveller app, admin, agency, hotel and vehicle portals, Express API gateway and PostgreSQL, six connected applications" width="1200" height="320"></picture></a>

TrekPal is a travel ecosystem of six interconnected applications for bidding, booking and trip management: a traveller mobile app and web portals for admins, travel agencies, hotel managers and vehicle providers. npm-workspaces monorepo, shared UI library, central Express API gateway over REST and WebSocket, 20-model Prisma/PostgreSQL schema. [Repository](https://github.com/AliTajikPrjacc/TrekPal)

<table>
<tr>
<td width="58%" valign="top"><a href="https://github.com/AliTajikPrjacc/secure-containerized-web-app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-secure-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-secure-light.svg"><img src="assets/v7-secure-light.svg" alt="Secure Containerized Web App: NGINX, Flask and Gunicorn, authenticated Redis, fail-closed Docker secrets, cap_drop, healthchecks and Docker Scout scans" width="580" height="320"></picture></a>

Hardened NGINX + Flask/Gunicorn + authenticated Redis stack: fail-closed Docker secrets, internal backend network, `cap_drop: ALL`, no-new-privileges, non-root, read-only filesystems, resource limits, healthchecks on all three services, Scout scans and unit tests in the repo. [Repository](https://github.com/AliTajikPrjacc/secure-containerized-web-app)</td>
<td width="42%" valign="top"><a href="https://github.com/AliTajikPrjacc/Phishing-Website-Detection-by-Machine-Learning-Techniques"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-phishing-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-phishing-light.svg"><img src="assets/v7-phishing-light.svg" alt="Phishing Website Detection: 17 URL features, six models compared, XGBoost best at 86.4 percent held-out accuracy" width="580" height="320"></picture></a>

Accomplished **86.4% classification accuracy**, as measured on held-out test data, by extracting 17 URL and HTML features and comparing six models, with XGBoost best. Adaptation of an open project, credited in the repo. [Repository](https://github.com/AliTajikPrjacc/Phishing-Website-Detection-by-Machine-Learning-Techniques)</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/AliTajikPrjacc/Malware-Detection-ML-DL"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-malware-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-malware-light.svg"><img src="assets/v7-malware-light.svg" alt="Malware Detection: classical machine learning against CNN and transfer learning against LSTM and GRU on opcode sequences, static PE features" width="580" height="300"></picture></a>

Compared MLP, CNN on grayscale executable images, and LSTM/GRU on opcode sequences, using static PE features extracted with pefile. PyTorch and scikit-learn. [Repository](https://github.com/AliTajikPrjacc/Malware-Detection-ML-DL)</td>
<td width="58%" valign="top"><a href="https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-nslkdd-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-nslkdd-light.svg"><img src="assets/v7-nslkdd-light.svg" alt="NSL-KDD Intrusion Detection: SMOTE-balanced pipeline, four classifiers, 5-fold cross-validation" width="580" height="300"></picture></a>

Complete intrusion-detection pipeline on NSL-KDD: preprocessing, feature encoding, SMOTE class balancing, and Decision Tree, Random Forest and SVM classifiers compared with 5-fold cross-validation. [Repository](https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection)</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-gesture-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-gesture-light.svg"><img src="assets/v7-gesture-light.svg" alt="Real-Time Gesture Recognition: MediaPipe hand landmarks, 21 gestures, accuracy improved from 83 to 88 percent on held-out test data" width="580" height="320"></picture></a>

Accomplished an improvement from **83% to 88% test accuracy** across 21 gestures, as measured on held-out test data, by fine-tuning a MediaPipe landmark model, with a real-time webcam demo. [Repository](https://github.com/AliTajikPrjacc/RealTime-Gesture-Recognition-using-Mediapipe)</td>
<td width="50%" valign="top"><a href="https://github.com/AliTajikPrjacc/Real-Time-Sign-Language-Recognition"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v7-asl-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v7-asl-light.svg"><img src="assets/v7-asl-light.svg" alt="Sign Language Recognition: ASL alphabet A to Z and digits 0 to 9, MediaPipe hand cropping, CNNs and prediction smoothing" width="580" height="320"></picture></a>

Real-time ASL alphabet (A–Z) and digit (0–9) classification combining MediaPipe hand-landmark cropping with TensorFlow/Keras CNNs and prediction smoothing for stable live output. [Repository](https://github.com/AliTajikPrjacc/Real-Time-Sign-Language-Recognition)</td>
</tr>
</table>

## Toolbox

| Build | Predict | Secure and operate |
|---|---|---|
| Python, TypeScript, JavaScript | scikit-learn, PyTorch | Linux, Docker, Compose |
| React, Node.js, Express | TensorFlow/Keras, XGBoost | Kubernetes, NGINX |
| Flask, FastAPI, Django, Flutter | Pandas, NumPy, HistGradientBoosting | Prometheus, Grafana, Bash |
| PostgreSQL, Prisma, Supabase | OpenCV, MediaPipe, SMOTE | SSH hardening, iptables, ufw |
| Socket.io, REST APIs, Redux | model evaluation | Wireshark, tcpdump, GitHub Actions |

CI runs on every project repository above.

## Education

**BS Software Engineering** — COMSATS University Islamabad, Abbottabad Campus · 2022–2026 · CGPA **3.21/4.00**

Communication Day event organizing team, inviting 50+ schools across Abbottabad. Industrial Experts on Campus invitation team lead, approaching CEOs and industry experts.

## Contact

Open to junior full-stack, AI/ML and DevOps roles. Mardan, Pakistan.

[Live work](https://www.theparadigminstituteofficial.com/) &nbsp; [LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) &nbsp; [aliktajik@gmail.com](mailto:aliktajik@gmail.com)
