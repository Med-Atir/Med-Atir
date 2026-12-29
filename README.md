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

> [!NOTE]
> **Open to a 1–2 month summer internship from July 2027**, in Morocco or remote: network security, SOC or penetration testing.

---

## About me

- 🛡️ First-year engineering student in **information systems security** at ESI Rabat, after a DEUG in Applied Computer Science.
- 🔬 I learn a system by rebuilding a small version of it: an intrusion detector in Python, then natively in C++; semaphores without `semaphore.h`.
- 📏 I report numbers I can defend, together with their limits.
- 🤝 Used to working in a team and to real deadlines, from a five-person course project to a website delivered for a paying client.
- 🚩 Practicing offensive security on [Root-Me](https://www.root-me.org/Med_At).

---

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/NetSentry"><img src="https://med-atir.github.io/img/covers/netsentry.webp" alt="NetSentry"></a>
      <h3><a href="https://github.com/Med-Atir/NetSentry">NetSentry</a></h3>
      <sub>Personal project · Security & ML</sub>
      <p>A native network intrusion detection system in C++17 and Qt 6. It builds bidirectional flows with 30 features each and runs a two-stage <b>LightGBM → Isolation Forest</b> cascade on ONNX Runtime, with no Python at runtime.</p>
      <p>📊 <b>0.91</b> macro F1 on 1.33M held-out flows · <b>98%</b> accuracy · <b>428K</b> packets replayed, zero crashes</p>
      <code>C++17</code> <code>Qt 6</code> <code>PcapPlusPlus</code> <code>ONNX Runtime</code> <code>SQLite</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.fayoufitness.ma"><img src="https://med-atir.github.io/img/covers/fayou.webp" alt="FAYOU Fitness"></a>
      <h3><a href="https://www.fayoufitness.ma">FAYOU Fitness</a></h3>
      <sub>Client work · Full-stack & security · Team of 2</sub>
      <p>Website and owner app of a Casablanca fitness-equipment retailer, live in production. I led the public website, ran its <b>OWASP security audit</b> and set up the deployment.</p>
      <p>📊 <b>78/78</b> browser tests, 28 of them security tests · <b>0</b> exploitable flaws found · strict CSP, no tracking before consent</p>
      <code>Django REST</code> <code>PostgreSQL</code> <code>Docker</code> <code>Caddy</code> <code>OWASP ZAP</code>
      <br><sub>🔒 Private repository (client work); the site is public.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/Sokoban"><img src="https://med-atir.github.io/img/covers/sokoban.webp" alt="Sokoban"></a>
      <h3><a href="https://github.com/Med-Atir/Sokoban">Sokoban</a></h3>
      <sub>ESI team project · Lead of 5</sub>
      <p>A complete puzzle game in plain C. I set the three-layer architecture and the header contracts so five people could work in parallel, then wrote the engine core, undo/redo and a <b>BFS solver</b> for hints and optimal solutions. <a href="https://github.com/Med-Atir/Sokoban_Demo">Demo</a></p>
      <code>C17</code> <code>SDL3</code> <code>CMake</code> <code>Valgrind</code> <code>AddressSanitizer</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Med-Atir/posix-semaphores-from-scratch"><img src="https://med-atir.github.io/img/covers/posix.webp" alt="Semaphores from scratch"></a>
      <h3><a href="https://github.com/Med-Atir/posix-semaphores-from-scratch">Semaphores from scratch</a></h3>
      <sub>ESI course work · Operating systems</sub>
      <p>Dijkstra's P and V rebuilt with <b>no OS synchronisation primitives</b>, twice: with processes (mmap, SIGSTOP/SIGCONT) and with threads (pthreads, sigwait), to solve the producer–consumer problem. The report documents lost wake-ups and multi-core limits.</p>
      <code>C</code> <code>Linux</code> <code>POSIX signals</code> <code>mmap</code> <code>pthreads</code>
    </td>
  </tr>
</table>

### More projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| **[NetAssas](https://github.com/Med-Atir/NetAssas)** | My first intrusion detector: a Windows packet sniffer that scores live traffic with XGBoost and an Isolation Forest, and can block a flagged IP. NetSentry replaced it. | `Python` `Scapy` `XGBoost` `PyQt6` |
| **[E-Class Desktop](https://github.com/Med-Atir/E-class-desktop-version-)** | E-learning app for professors and students: 11 screens for two roles, designed in UML first, with one class owning every database query. | `C++` `Qt 6` `SQLite` `UML` |
| **[E-Class Web](https://github.com/Med-Atir/E-class-web-version-)** | The web version of E-Class in native PHP: session-based roles and a MySQL schema of 8 tables with strict foreign keys. | `PHP` `MySQL` `JavaScript` |
| **[SOR Calculator](https://github.com/Med-Atir/SOR_Calculator)** | Solver for linear systems by successive over-relaxation that checks convergence before iterating and shows every step. Team of 2. | `Python` `NumPy` `PyQt6` |
| **Data analysis** | The five projects behind my freeCodeCamp certification: [Sea Level Predictor](https://github.com/Med-Atir/Sea-Level-Predictor), [Page View Time Series](https://github.com/Med-Atir/Page-View-Time-Series-Visualizer), [Medical Data Visualizer](https://github.com/Med-Atir/Medical-Data-Visualizer), [Demographic Data Analyzer](https://github.com/Med-Atir/Demographic-Data-Analyzer), [Mean-Variance-SD Calculator](https://github.com/Med-Atir/MVSD_Calculator). | `Pandas` `NumPy` `Matplotlib` `Seaborn` |

📖 Every project has a case study (what it does, my role, results and known limits) on **[my portfolio](https://med-atir.github.io/#work)**.

---

## Certifications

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

<details>
<summary><b>15 certifications, each verifiable online</b> (click to see the list)</summary>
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

## Toolbox

| Area | Tools |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E) |
| **Security** | ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-465362?style=flat-square) ![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-000000?style=flat-square&logo=owasp&logoColor=white) ![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) ![PcapPlusPlus](https://img.shields.io/badge/PcapPlusPlus-0B4F8A?style=flat-square) ![Scapy](https://img.shields.io/badge/Scapy-2B5B84?style=flat-square) ![Autopsy](https://img.shields.io/badge/Autopsy-00599C?style=flat-square) |
| **Machine learning** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| **Systems** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Qt](https://img.shields.io/badge/Qt_6-41CD52?style=flat-square&logo=qt&logoColor=white) ![SDL3](https://img.shields.io/badge/SDL3-173A63?style=flat-square) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Valgrind](https://img.shields.io/badge/Valgrind-B12121?style=flat-square) |
| **Web & ops** | ![Django](https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

<p align="center">
  <b>Want to talk about an internship or a project?</b><br>
  <a href="https://med-atir.github.io/#contact">Get in touch through my portfolio</a> · <a href="https://www.linkedin.com/in/atir-mohammed-a00a2434b/">LinkedIn</a>
</p>
