<h1 align="center">Mohammed Atir</h1>

<p align="center">
  <b>Cybersecurity engineering student who builds real security tools, and ships them.</b><br>
  Information Systems Security and Cyber Defense (ISSIC) · ESI Rabat, Morocco
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1200&color=3B82F6&center=true&vCenter=true&width=640&lines=Network+intrusion+detection+in+C%2B%2B;Machine+learning+for+security;Linux+and+low-level+systems;Web+security+audits+(OWASP)" alt="Network intrusion detection in C++ · Machine learning for security · Linux and low-level systems · Web security audits" />
</p>

<p align="center">
  <a href="https://med-atir.github.io"><img src="https://img.shields.io/badge/Portfolio-med--atir.github.io-3B82F6?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/atir-mohammed-a00a2434b/"><img src="https://img.shields.io/badge/LinkedIn-atir--mohammed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.root-me.org/Med_At"><img src="https://img.shields.io/badge/Root--Me-Med__At-1F2937?style=for-the-badge" alt="Root-Me"></a>
  <a href="https://med-atir.github.io/CV-fr.pdf"><img src="https://img.shields.io/badge/CV-French-16A34A?style=for-the-badge&logo=readdotcv&logoColor=white" alt="CV in French"></a>
  <a href="https://med-atir.github.io/CV.pdf"><img src="https://img.shields.io/badge/CV-English-16A34A?style=for-the-badge&logo=readdotcv&logoColor=white" alt="CV in English"></a>
</p>

<p align="center">
  <a href="#-netsentry-in-depth">NetSentry</a> ·
  <a href="#-featured-work">Projects</a> ·
  <a href="#-experience">Experience</a> ·
  <a href="#-education">Education</a> ·
  <a href="#-certifications">Certifications</a> ·
  <a href="#-toolbox">Toolbox</a> ·
  <a href="#-github-activity">Activity</a> ·
  <a href="#-contact">Contact</a>
</p>

> [!NOTE]
> **Open to a 1–2 month summer internship from July 2027**, in Morocco or remote: network security, SOC or penetration testing.

---

## 👋 About me

- 🛡️ First-year engineering student in **information systems security** at ESI Rabat, after a DEUG in Applied Computer Science.
- 🔬 I learn a system by rebuilding a small version of it: an intrusion detector in Python, then natively in C++; semaphores without `semaphore.h`.
- 📏 I report numbers I can defend, together with their limits.
- 🤝 Used to working in a team and to real deadlines, from a five-person course project to a website delivered for a paying client.

<table>
  <tr>
    <td align="center" width="25%"><h3>0.91</h3><sub>macro F1 of my C++ intrusion detector</sub></td>
    <td align="center" width="25%"><h3>13+</h3><sub>projects, from low-level C to a live client site</sub></td>
    <td align="center" width="25%"><h3>78/78</h3><sub>security and browser tests passed on a paid client site</sub></td>
    <td align="center" width="25%"><h3>15</h3><sub>certifications, each verifiable online</sub></td>
  </tr>
</table>

### 🌱 Right now

- 🚩 Practicing offensive security on [Root-Me](https://www.root-me.org/Med_At): web, network and system challenges.
- 🐍 Learning **Django** through a course project at ESI.
- 🧠 Next for NetSentry: better botnet and infiltration recall, and a throughput benchmark.

---

## 🔎 NetSentry in depth

<p align="center">
  <a href="https://github.com/Med-Atir/NetSentry"><img src="https://med-atir.github.io/img/covers/netsentry.webp" width="820" alt="NetSentry replaying a capture, with its detection results"></a>
</p>

**The problem.** Signature-only sniffers miss new kinds of traffic, and Python ML pipelines are heavy to ship as a desktop tool. I wanted a self-contained native NIDS that names known attacks confidently and still surfaces unusual flows, without flooding the analyst with alerts.

**How it works**

```mermaid
flowchart LR
    A["Live interface<br/>or pcap file"] --> B["PcapPlusPlus<br/>L2–L4 decoding, TCP flags"]
    B --> C["FlowManager<br/>5-tuple flows, 1 s eviction<br/>30 features per flow"]
    C --> D{"Stage 1<br/>LightGBM on ONNX Runtime"}
    D -- "attack above its<br/>calibrated threshold" --> F["Alert"]
    D -- "confidently benign" --> G["Benign"]
    D -- "uncertain" --> E{"Stage 2<br/>Isolation Forest"}
    E -- "anomaly" --> F
    E -- "normal" --> G
    F --> H[("SQLite log")]
    F --> I["Qt 6 dashboard"]
```

- **Stage 1** reports an attack only above a per-class calibrated threshold (0.85–0.90), so it stays quiet when unsure.
- **Stage 2** is trained on benign traffic only, and gives a second opinion on the flows Stage 1 could not decide.
- Results reach the Qt 6 interface through queued signals and are stored with timestamp, 5-tuple, scores and severity.

**Results**

| Measure | Result |
| :--- | :--- |
| Accuracy on 1,331,907 held-out CSE-CIC-IDS2018 flows | **98%** |
| Macro F1 across 6 classes | **0.91** |
| DoS, DDoS and brute force | **F1 1.00** |
| Isolation Forest ROC-AUC | **0.86** |
| Botnet flows flagged by Stage 2, at 5% false alarms | **56%** (Stage 1 recall alone: 0.55) |
| MACCDC 2012 replay | **428,713 packets**, no crashes |

**Known limits.** Botnet and infiltration recall is still weak, live HTTPS traffic differs from the training data, and throughput has not been benchmarked yet.

<p>
  <code>C++17</code> <code>Qt 6</code> <code>PcapPlusPlus</code> <code>ONNX Runtime</code> <code>LightGBM</code> <code>Isolation Forest</code> <code>SQLite</code>
  · <a href="https://github.com/Med-Atir/NetSentry"><b>Source code</b></a>
</p>

---

## 🚀 Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.fayoufitness.ma"><img src="https://med-atir.github.io/img/covers/fayou.webp" alt="FAYOU Fitness"></a>
      <h3><a href="https://www.fayoufitness.ma">FAYOU Fitness</a></h3>
      <sub>Client work · Full-stack & security · Team of 2</sub>
      <p>Website and owner app of a Casablanca fitness-equipment retailer, live in production. I led the public website, ran its <b>OWASP security audit</b> and set up the deployment.</p>
      <p>🔐 The public site is pre-rendered and calls only three public API routes, so it has no database, account or admin surface to attack. Strict CSP with no inline scripts, and no Meta tracking before consent (Moroccan Law 09-08).</p>
      <p>📊 <b>78/78</b> browser tests, 28 of them security tests · <b>53/53</b> manual checks · <b>0</b> exploitable flaws found</p>
      <code>Django REST</code> <code>PostgreSQL</code> <code>Docker</code> <code>Caddy</code> <code>OWASP ZAP</code>
      <br><sub>🔒 Private repository (client work); the site is public.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/Sokoban"><img src="https://med-atir.github.io/img/covers/sokoban.webp" alt="Sokoban"></a>
      <h3><a href="https://github.com/Med-Atir/Sokoban">Sokoban</a></h3>
      <sub>ESI team project · Lead of 5</sub>
      <p>A complete puzzle game in plain C. I set the three-layer architecture (core, storage, UI) and the header contracts so five people could work in parallel, then wrote the main loop, the undo/redo stacks and a <b>BFS solver</b> for hints and optimal solutions.</p>
      <p>📊 Deadlock detection · step-by-step replays · memory checked with <b>Valgrind</b> and <b>AddressSanitizer</b></p>
      <code>C17</code> <code>SDL3</code> <code>CMake</code> <code>Valgrind</code>
      <br><sub>➕ <a href="https://github.com/Med-Atir/Sokoban_Demo">Extended version</a> with SQLite and a level editor.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/posix-semaphores-from-scratch"><img src="https://med-atir.github.io/img/covers/posix.webp" alt="Semaphores from scratch"></a>
      <h3><a href="https://github.com/Med-Atir/posix-semaphores-from-scratch">Semaphores from scratch</a></h3>
      <sub>ESI course work · Operating systems</sub>
      <p>Dijkstra's P and V rebuilt with <b>no OS synchronisation primitives</b>, twice. Processes share the buffer through <code>mmap</code> and sleep with SIGSTOP/SIGCONT; threads use an O(1) waiting queue and <code>sigwait</code>, which closes the lost wake-up window.</p>
      <p>📄 A technical report compares both versions and documents their limits on multi-core CPUs.</p>
      <code>C</code> <code>Linux</code> <code>POSIX signals</code> <code>mmap</code> <code>pthreads</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/NetAssas"><img src="https://med-atir.github.io/img/covers/netassas.webp" alt="NetAssas"></a>
      <h3><a href="https://github.com/Med-Atir/NetAssas">NetAssas</a></h3>
      <sub>Personal project · Security & ML · Prototype of NetSentry</sub>
      <p>My first intrusion detector: a Windows sniffer that scores live traffic with <b>XGBoost</b> and an <b>Isolation Forest</b>, and can block a flagged IP through the Windows Firewall. The local IP is whitelisted so the tool cannot lock its own host out.</p>
      <p>📦 Ships as one Windows executable that needs no Python install.</p>
      <code>Python</code> <code>Scapy</code> <code>Npcap</code> <code>XGBoost</code> <code>PyQt6</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/E-class-desktop-version-"><img src="https://med-atir.github.io/img/covers/eclass-desktop.webp" alt="E-Class Desktop"></a>
      <h3><a href="https://github.com/Med-Atir/E-class-desktop-version-">E-Class Desktop</a></h3>
      <sub>Course project · Object-oriented programming</sub>
      <p>A Qt app where professors run virtual classes and students follow them: documents, videos, homework, announcements and questions. Designed in UML first, then built in C++ on an adapted MVC design.</p>
      <p>📊 <b>11</b> screens for two roles · <b>1</b> class owns every database query</p>
      <code>C++</code> <code>Qt 6</code> <code>SQLite</code> <code>CMake</code> <code>UML</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/E-class-web-version-"><img src="https://med-atir.github.io/img/covers/eclass-web.webp" alt="E-Class Web"></a>
      <h3><a href="https://github.com/Med-Atir/E-class-web-version-">E-Class Web</a></h3>
      <sub>Course project · Web programming</sub>
      <p>The web version of E-Class in native PHP, with no framework: session-based access for professors and students, enrolment by access code, file uploads and a Q&A section.</p>
      <p>📊 <b>8</b> MySQL tables with strict foreign keys · <b>2</b> roles with their own dashboards</p>
      <code>PHP</code> <code>MySQL</code> <code>HTML</code> <code>CSS</code> <code>JavaScript</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/SOR_Calculator"><img src="https://med-atir.github.io/img/covers/sor.webp" alt="SOR Calculator"></a>
      <h3><a href="https://github.com/Med-Atir/SOR_Calculator">SOR Calculator</a></h3>
      <sub>ESI course work · Matrix algebra · Team of 2</sub>
      <p>A desktop solver for linear systems by successive over-relaxation. It checks convergence (ρ &lt; 1) before it iterates, estimates the optimal relaxation factor ω and shows every step.</p>
      <p>📊 Systems up to <b>10×10</b> from the interface</p>
      <code>Python</code> <code>NumPy</code> <code>PyQt6</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/Sea-Level-Predictor"><img src="https://med-atir.github.io/img/covers/data-analysis.webp" alt="Data analysis projects"></a>
      <h3>Data analysis</h3>
      <sub>freeCodeCamp certification · 5 projects</sub>
      <p>The five tested projects behind my Data Analysis with Python certification:</p>
      <ul>
        <li><a href="https://github.com/Med-Atir/Sea-Level-Predictor">Sea Level Predictor</a>: projection to 2050 from two regressions</li>
        <li><a href="https://github.com/Med-Atir/Page-View-Time-Series-Visualizer">Page View Time Series Visualizer</a></li>
        <li><a href="https://github.com/Med-Atir/Medical-Data-Visualizer">Medical Data Visualizer</a></li>
        <li><a href="https://github.com/Med-Atir/Demographic-Data-Analyzer">Demographic Data Analyzer</a></li>
        <li><a href="https://github.com/Med-Atir/MVSD_Calculator">Mean-Variance-SD Calculator</a></li>
      </ul>
      <code>Pandas</code> <code>NumPy</code> <code>Matplotlib</code> <code>Seaborn</code>
    </td>
  </tr>
</table>

📖 Every project has a full case study (the problem, what I built, results and known limits) on **[my portfolio](https://med-atir.github.io/#work)**.

---

## 💼 Experience

| When | Role | Where | What I did |
| :--- | :--- | :--- | :--- |
| Dec 2026 | **Full-Stack Developer**, freelance | FAYOU Fitness, Casablanca | Public website, security audit and deployment for a fitness-equipment retailer, in a team of two. Live at [fayoufitness.ma](https://www.fayoufitness.ma). |
| 2024 – 2026 | **Computer Science Tutor** | University residence club, El Jadida | Weekly sessions for first-year students on algorithms and data structures in C/C++, and on SQL and relational modelling. |
| 2024 – 2025 | **President** | Iron Will Sports Club, Faculty of Sciences | Ran the club's governance and organised campus sports events. |
| 2024 – 2026 | **IT Lead** | University residence sports club, El Jadida | Managed member records, event scheduling and digital communications. |

## 🎓 Education

| When | Degree | School |
| :--- | :--- | :--- |
| 2026 – 2029 (expected) | **Engineering degree**, Information Systems Security and Cyber Defense (ISSIC) | ESI Rabat |
| 2024 – 2026 | **DEUG in Applied Computer Science** | Faculty of Sciences, Chouaïb Doukkali University, El Jadida |

🗣️ **Languages:** Arabic (native) · French (fluent) · English (professional)

---

## 🏆 Certifications

<p align="center">
  <a href="https://www.credly.com/badges/7dbd8a21-e05d-4d43-a4b0-d147d3f87e23"><img src="https://med-atir.github.io/img/badges/7dbd8a21.webp" width="72" alt="IBM: Incident Response and Systems Forensics" title="IBM · Incident Response and Systems Forensics"></a>
  <a href="https://www.credly.com/badges/31efc12f-8d17-4a61-b54c-e2e09e146be8"><img src="https://med-atir.github.io/img/badges/31efc12f.webp" width="72" alt="IBM: Security Operations and Management" title="IBM · Security Operations and Management"></a>
  <a href="https://www.credly.com/badges/efe86c05-ed8f-4191-ab73-d9a34fbdd724"><img src="https://med-atir.github.io/img/badges/efe86c05.webp" width="72" alt="IBM: Vulnerability Management" title="IBM · Vulnerability Management"></a>
  <a href="https://www.credly.com/badges/e0706273-df9c-4b12-ac49-1d88f0ee24a1"><img src="https://med-atir.github.io/img/badges/e0706273.webp" width="72" alt="IBM: System and Network Security" title="IBM · System and Network Security"></a>
  <a href="https://www.credly.com/badges/1603372c-e16c-4875-a3df-a7da564c6fa7"><img src="https://med-atir.github.io/img/badges/1603372c.webp" width="72" alt="IBM: Cloud Security" title="IBM · Cloud Security"></a>
  <a href="https://www.credly.com/badges/86a70656-b473-47f6-a679-4da08ed20793"><img src="https://med-atir.github.io/img/badges/86a70656.webp" width="72" alt="IBM: Governance, Risk, Compliance and Data Privacy" title="IBM · Governance, Risk, Compliance and Data Privacy"></a>
  <a href="https://learn.opswatacademy.com/certificate/8Z-yS2ktUA"><img src="https://med-atir.github.io/img/badges/opswat-ocfa.webp" width="72" alt="OPSWAT: Cybersecurity Fundamentals Associate (OCFA)" title="OPSWAT · Cybersecurity Fundamentals Associate (OCFA)"></a>
  <a href="https://learn.opswatacademy.com/certificate/TNe5i99r6g"><img src="https://med-atir.github.io/img/badges/opswat-icip.webp" width="72" alt="OPSWAT: Introduction to Critical Infrastructure Protection (ICIP)" title="OPSWAT · Introduction to Critical Infrastructure Protection (ICIP)"></a>
  <a href="https://www.credly.com/badges/c74019c7-e8af-4c27-9dc2-f584548a14a1"><img src="https://med-atir.github.io/img/badges/c74019c7.webp" width="72" alt="Cisco: Introduction to Cybersecurity" title="Cisco · Introduction to Cybersecurity"></a>
</p>
<p align="center">
  <a href="https://learn.365datascience.com/certificates/CC-4FB43C963A/"><img src="https://med-atir.github.io/img/badges/365-pytorch.webp" width="60" alt="365 Data Science: Deep Learning with PyTorch" title="365 Data Science · Deep Learning with PyTorch"></a>
  <a href="https://learn.365datascience.com/certificates/CC-C60E8838AB/"><img src="https://med-atir.github.io/img/badges/365-data-eng.webp" width="60" alt="365 Data Science: Intro to Data Engineering" title="365 Data Science · Intro to Data Engineering"></a>
  <a href="https://www.kaggle.com/learn/certification/mohammedatir97/intermediate-machine-learning"><img src="https://med-atir.github.io/img/badges/kaggle-intermediate.webp" width="60" alt="Kaggle: Intermediate Machine Learning" title="Kaggle · Intermediate Machine Learning"></a>
  <a href="https://www.kaggle.com/learn/certification/mohammedatir97/intro-to-machine-learning"><img src="https://med-atir.github.io/img/badges/kaggle-intro.webp" width="60" alt="Kaggle: Intro to Machine Learning" title="Kaggle · Intro to Machine Learning"></a>
  <a href="https://www.freecodecamp.org/certification/fcc-f9feb33e-a247-4e51-9a81-c4967d3ab239/data-analysis-with-python-v7"><img src="https://med-atir.github.io/img/badges/fcc-data.webp" width="60" alt="freeCodeCamp: Data Analysis with Python" title="freeCodeCamp · Data Analysis with Python"></a>
  <a href="https://www.freecodecamp.org/certification/fcc-f9feb33e-a247-4e51-9a81-c4967d3ab239/foundational-c-sharp-with-microsoft"><img src="https://med-atir.github.io/img/badges/fcc-csharp.webp" width="60" alt="freeCodeCamp: Foundational C# with Microsoft" title="freeCodeCamp · Foundational C# with Microsoft"></a>
</p>

<details>
<summary><b>All 15 certifications, each verifiable online</b> (click to see the list)</summary>
<br>

**Cybersecurity**
- **IBM:** [Incident Response and Systems Forensics](https://www.credly.com/badges/7dbd8a21-e05d-4d43-a4b0-d147d3f87e23) · [Security Operations and Management](https://www.credly.com/badges/31efc12f-8d17-4a61-b54c-e2e09e146be8) · [Vulnerability Management](https://www.credly.com/badges/efe86c05-ed8f-4191-ab73-d9a34fbdd724) · [System and Network Security](https://www.credly.com/badges/e0706273-df9c-4b12-ac49-1d88f0ee24a1) · [Cloud Security](https://www.credly.com/badges/1603372c-e16c-4875-a3df-a7da564c6fa7) · [Governance, Risk, Compliance and Data Privacy](https://www.credly.com/badges/86a70656-b473-47f6-a679-4da08ed20793)
- **OPSWAT:** [Cybersecurity Fundamentals Associate (OCFA)](https://learn.opswatacademy.com/certificate/8Z-yS2ktUA) · [Introduction to Critical Infrastructure Protection (ICIP)](https://learn.opswatacademy.com/certificate/TNe5i99r6g)
- **Cisco:** [Introduction to Cybersecurity](https://www.credly.com/badges/c74019c7-e8af-4c27-9dc2-f584548a14a1)

**AI, data and programming**
- **365 Data Science:** [Deep Learning with PyTorch](https://learn.365datascience.com/certificates/CC-4FB43C963A/) · [Intro to Data Engineering](https://learn.365datascience.com/certificates/CC-C60E8838AB/)
- **Kaggle:** [Intermediate Machine Learning](https://www.kaggle.com/learn/certification/mohammedatir97/intermediate-machine-learning) · [Intro to Machine Learning](https://www.kaggle.com/learn/certification/mohammedatir97/intro-to-machine-learning)
- **freeCodeCamp:** [Data Analysis with Python](https://www.freecodecamp.org/certification/fcc-f9feb33e-a247-4e51-9a81-c4967d3ab239/data-analysis-with-python-v7) · [Foundational C# with Microsoft](https://www.freecodecamp.org/certification/fcc-f9feb33e-a247-4e51-9a81-c4967d3ab239/foundational-c-sharp-with-microsoft)

</details>

---

## 🧰 Toolbox

| Area | Tools |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E) |
| **Security** | ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-465362?style=flat-square) ![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-000000?style=flat-square&logo=owasp&logoColor=white) ![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) ![PcapPlusPlus](https://img.shields.io/badge/PcapPlusPlus-0B4F8A?style=flat-square) ![Scapy](https://img.shields.io/badge/Scapy-2B5B84?style=flat-square) ![Autopsy](https://img.shields.io/badge/Autopsy-00599C?style=flat-square) |
| **Machine learning** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| **Systems** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Qt](https://img.shields.io/badge/Qt_6-41CD52?style=flat-square&logo=qt&logoColor=white) ![SDL3](https://img.shields.io/badge/SDL3-173A63?style=flat-square) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Valgrind](https://img.shields.io/badge/Valgrind-B12121?style=flat-square) |
| **Web & ops** | ![Django](https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## 📈 GitHub activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Med-Atir&theme=tokyonight" width="100%" alt="Contributions in the last year">
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Med-Atir&theme=tokyonight" width="49%" alt="Top languages by commit">
  <img src="https://streak-stats.demolab.com/?user=Med-Atir&theme=tokyonight&hide_border=true" width="49%" alt="Contribution streak">
</p>

---

## 📬 Contact

<p align="center">
  <b>Looking for an intern who builds, measures and explains?</b><br>
  <a href="https://med-atir.github.io/#contact">Get in touch through my portfolio</a> · <a href="https://www.linkedin.com/in/atir-mohammed-a00a2434b/">LinkedIn</a> · <a href="https://med-atir.github.io/CV-fr.pdf">CV (French)</a> · <a href="https://med-atir.github.io/CV.pdf">CV (English)</a>
</p>
