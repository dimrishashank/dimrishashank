<p align="center">
  <img src="assets/graphics/profile/hero-banner.svg" alt="Shashank Dimri - Software Engineer Portfolio Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/dimrishashank"><img src="https://img.shields.io/badge/GitHub-dimrishashank-181717?style=flat&logo=github" alt="GitHub Profile"/></a>
  <a href="mailto:shashanklucky190@gmail.com"><img src="https://img.shields.io/badge/Email-shashanklucky190%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Focus-Backend_%7C_Full--Stack_%7C_Applied_AI-00F2FE?style=flat" alt="Primary Focus"/>
  <img src="https://img.shields.io/badge/Status-Open_to_Opportunities-10B981?style=flat" alt="Status"/>
</p>

<p align="center">
  <img src="assets/graphics/profile/section-divider.svg" alt="Divider" width="80%"/>
</p>

## 👨‍💻 Engineering Profile

I am a software engineer focused on building reliable, end-to-end software systems. My work bridges structured backend architectures, object-oriented systems design, and applied machine learning models for computer vision and predictive risk intelligence.

- **Backend Architecture & Data Access:** Designing concurrent TCP/IP network servers, modular Data Access Object (DAO) layers, relational database persistence (MySQL/SQLite), and structured RESTful service contracts.
- **Applied Machine Learning & CV:** Implementing practical ML systems—from real-time biomechanical pose estimation and joint-angle tracking (MediaPipe) to supply-chain risk forecasting with explainable AI (XGBoost, PyTorch, SHAP).
- **Modern Full-Stack Engineering:** Developing responsive, component-driven user interfaces using TypeScript, React 18, and Tailwind CSS backed by Python and Java application services.

*Actively seeking Software Engineering, Backend Developer, Full-Stack, and Applied AI/ML internship and entry-level opportunities.*

<p align="center">
  <img src="assets/graphics/profile/section-divider.svg" alt="Divider" width="80%"/>
</p>

## 🚀 Featured Engineering Projects

### 1. EMG-Based AI Prosthetic Hand Control (Embedded AI &amp; Biosignals)
<p align="center">
  <a href="https://github.com/dimrishashank/EMG-Prosthetic-Hand-Control">
    <img src="assets/graphics/showcase/card-emg-prosthetic.svg" alt="EMG-Based AI Prosthetic Hand Control Architecture" width="100%"/>
  </a>
</p>

- **Repository:** [dimrishashank/EMG-Prosthetic-Hand-Control](https://github.com/dimrishashank/EMG-Prosthetic-Hand-Control)
- **Engineered Solution:** A five-finger prototype uses paired muscle and force signals for training, then sEMG alone at runtime. The dataset covers 10,000 observations and 1,880 windows across four subjects and five loads.
- **Key Technical Highlight:** Compact `112,932`-parameter PyTorch `1D-CNN + Bi-LSTM` (`94.71%` 3-zone chrono accuracy, `72.95 ms` timing budget) and `Hybrid RF LUT` (`72.0 ms` timing budget) paired with staggered-servo Arduino C++ firmware (`12 ms` tick).
- **Core Stack:** `Python` `PyTorch` `Scikit-Learn` `Arduino C++` `sEMG` `Signal Processing`

---

### 2. AI Sports Performance &amp; Biomechanics Platform
<p align="center">
  <a href="https://github.com/dimrishashank/Ai-Sports-platform">
    <img src="assets/graphics/showcase/card-ai-sports.svg" alt="AI Sports Analytics Platform Architecture & Pose Estimation" width="100%"/>
  </a>
</p>

- **Repository:** [dimrishashank/Ai-Sports-platform](https://github.com/dimrishashank/Ai-Sports-platform)
- **Problem Statement:** Athletic performance evaluation often relies on subjective observation or manual repetition logging, resulting in undetected biomechanical deviations and unmeasured athletic fatigue.
- **Engineered Solution:** Formulated an end-to-end analytics platform executing real-time body landmark detection, automated repetition counting, form deviation scoring, and joint-angle telemetry.
- **Key Technical Highlight:** Couples a MediaPipe computer vision inference pipeline with a Flask REST API backend and a high-performance React 18 / TypeScript interface with Bun and Tailwind CSS.
- **Core Stack:** `TypeScript` `React 18` `Python` `Flask` `MediaPipe` `MongoDB` `Tailwind CSS`

---

### 3. Supply Chain Disruption Risk Intelligence Framework
<p align="center">
  <a href="https://github.com/dimrishashank/Supply-Chain-Disruption-Prediction">
    <img src="assets/graphics/showcase/card-supply-chain.svg" alt="Supply Chain Risk Intelligence Framework & SHAP Explainability" width="100%"/>
  </a>
</p>

- **Repository:** [dimrishashank/Supply-Chain-Disruption-Prediction](https://github.com/dimrishashank/Supply-Chain-Disruption-Prediction)
- **Problem Statement:** Modern electronics and clean-energy supply chains suffer from abrupt disruption across critical raw materials without sufficient early-warning telemetry.
- **Engineered Solution:** Formulated a predictive risk framework forecasting commodity supply shocks across DRAM, Neon, Copper, and Lithium within an actionable 4-week forecast horizon.
- **Key Technical Highlight:** Benchmarks XGBoost gradient-boosted trees against PyTorch neural classifiers, incorporating SHAP feature attribution to provide transparent, interpretable risk signals.
- **Core Stack:** `Python` `XGBoost` `PyTorch` `SHAP` `Scikit-Learn` `Streamlit` `Pandas`

---

### 4. Custom Multithreaded HTTP Web Server
<p align="center">
  <a href="https://github.com/dimrishashank/Custom-Multithreaded-HTTP-Web-Server">
    <img src="assets/graphics/showcase/card-http-server.svg" alt="Custom Multithreaded HTTP Web Server Architecture" width="100%"/>
  </a>
</p>

- **Repository:** [dimrishashank/Custom-Multithreaded-HTTP-Web-Server](https://github.com/dimrishashank/Custom-Multithreaded-HTTP-Web-Server)
- **Problem Statement:** Single-threaded and naive thread-per-connection servers suffer head-of-line blocking, thread-creation overhead, and socket drops under high concurrent traffic.
- **Engineered Solution:** Built an HTTP/1.1 web server in Core Java using TCP `ServerSocket`, a pre-warmed bounded `ThreadPoolExecutor`, dynamic header routing, and an in-memory GZIP/ETag static asset cache.
- **Key Technical Highlight:** A short Linux loopback test of GET /api/info v2 completed 10,000 requests at concurrency 250, with 21,567.81 requests/s and zero reported failures. [View the report](https://github.com/dimrishashank/Custom-Multithreaded-HTTP-Web-Server/blob/main/benchmarks/linux_ab_results.txt)
- **Core Stack:** `Core Java` `TCP/IP Sockets` `ThreadPoolExecutor` `HTTP/1.1` `Concurrency` `Dynamic Routing`

---

### 5. Smart Library Management System (Enterprise Architecture)
<p align="center">
  <a href="https://github.com/dimrishashank/Library-Management-System">
    <img src="assets/graphics/showcase/card-library-system.svg" alt="Smart Library Management System 3-Tier DAO Architecture" width="100%"/>
  </a>
</p>

- **Repository:** [dimrishashank/Library-Management-System](https://github.com/dimrishashank/Library-Management-System)
- **Problem Statement:** Institutional resource systems require strict permission boundaries, transactional consistency, and auditable checkout lifecycles without SQL leakage into presentation code.
- **Engineered Solution:** Built a multi-tier management desktop application supporting Administrators, Librarians, and Students with dedicated operational dashboards, hold requests, and fine calculations.
- **Key Technical Highlight:** Implements strict 3-tier Data Access Object (DAO) patterns decoupling Java Swing UI components from relational persistence in MySQL via JDBC.
- **Core Stack:** `Java` `Java Swing` `MySQL` `JDBC` `DAO Pattern` `OOP Architecture`

---

### 6. VirtualEnvi — Interactive Experience Platform
<p align="center">
  <a href="https://github.com/dimrishashank/virtualenvi">
    <img src="assets/graphics/showcase/card-virtualenvi.svg" alt="VirtualEnvi Platform Reactive Motion Interface" width="100%"/>
  </a>
</p>

- **Repository:** [dimrishashank/virtualenvi](https://github.com/dimrishashank/virtualenvi) | **Live Application:** [virtualenvi.netlify.app](https://virtualenvi.netlify.app)
- **Problem Statement:** Engineering performant, visually engaging web interfaces that retain smooth transitions across diverse viewport sizes and bandwidth constraints.
- **Engineered Solution:** Developed a mobile-first responsive frontend platform featuring fluid layout animations, modular component composition, and automated cloud delivery.
- **Key Technical Highlight:** Leverages Framer Motion for declarative physics-based UI transitions and micro-interactions, continuously deployed on Netlify.
- **Core Stack:** `React.js` `JavaScript` `Framer Motion` `CSS3` `Netlify`

<p align="center">
  <img src="assets/graphics/profile/section-divider.svg" alt="Divider" width="80%"/>
</p>

## 🛠️ Technical Competencies

| Engineering Domain | Technologies &amp; Frameworks |
|---|---|
| **Programming Languages** | Java, Python, TypeScript, JavaScript, SQL, HTML5/CSS3 |
| **Backend &amp; Systems** | Core Java Concurrency, TCP/IP Sockets, HTTP/1.1, Flask, JDBC, RESTful API Design, DAO Pattern, OOP |
| **Machine Learning &amp; CV** | PyTorch, XGBoost, MediaPipe (Pose Estimation), SHAP (Explainable AI), Scikit-Learn |
| **Frontend Engineering** | React 18, Tailwind CSS, Framer Motion, Component-Driven Composition |
| **Data &amp; Developer Tools** | MySQL, Git, GitHub, Bun, Netlify, Vite, Jupyter Notebooks |

<p align="center">
  <img src="assets/graphics/profile/section-divider.svg" alt="Divider" width="80%"/>
</p>

## 📐 Core Engineering Principles

- **Decoupled Architecture:** Enforcing clean separation between presentation, domain models, and persistence layers for long-term maintainability and testability.
- **Model Explainability:** Treating interpretability (SHAP, feature attribution) as a first-class requirement in applied machine learning pipelines.
- **Type Safety &amp; Contracts:** Utilizing TypeScript and strongly typed Java domain models to prevent runtime regressions and maintain explicit API boundaries.

<p align="center">
  <img src="assets/graphics/profile/section-divider.svg" alt="Divider" width="80%"/>
</p>

## 📬 Contact &amp; Collaboration

- **GitHub:** [@dimrishashank](https://github.com/dimrishashank)
- **Direct Email:** [shashanklucky190@gmail.com](mailto:shashanklucky190@gmail.com)
- **Location:** Open to Remote &amp; On-Site Software Engineering Roles
