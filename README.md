<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,35:1e3a8a,70:4f46e5,100:7c3aed&height=180&section=header&text=JANAKI%20RAM&fontSize=44&fontColor=f8fafc&animation=fadeIn&fontAlignY=35&desc=Backend%20and%20AI%20Systems%20%7C%20CSE%20(Data%20Science)&descAlignY=58&descSize=17" width="100%" alt="Janaki Ram Kolluru Banner" />

<h1 align="center">
  Hey, I'm <strong>Janaki Ram Kolluru</strong>
</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=60A5FA&center=true&vCenter=true&repeat=true&width=680&height=42&lines=Backend+%26+AI+Systems;B.Tech+CSE+(Data+Science)+at+VNRVJIET;Search+%26+Retrieval+Pipelines+%7C+Async+Backends;Technical+Head+at+CSI+VNRVJIET" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://janakiram.tech">
    <img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/janaki-ram-k">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:janakiram.kolluru08@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

---

## About Me

I'm a B.Tech student in Computer Science and Engineering (Data Science) at VNR Vignana Jyothi Institute of Engineering & Technology (VNRVJIET), Hyderabad (2024 - 2028, CGPA: 9.13 / 10), and Technical Head at CSI VNRVJIET.

I mostly build backend services, search and retrieval pipelines, and full-stack web apps with TypeScript, Node.js, Python, FastAPI, PostgreSQL, and Qdrant.

Open to internships, projects, and good conversations.

---

## Projects

### [NoticeFlow](https://github.com/JKR0805/NoticeFlow) | Async Document Processing & Workflow Engine

![TypeScript](https://img.shields.io/badge/TypeScript-1E293B?style=flat-square&logo=typescript&logoColor=3178C6)
![Node.js](https://img.shields.io/badge/Node.js-1E293B?style=flat-square&logo=nodedotjs&logoColor=339933)
![Express](https://img.shields.io/badge/Express-1E293B?style=flat-square&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=FFD43B)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E293B?style=flat-square&logo=postgresql&logoColor=60A5FA)
![PGMQ](https://img.shields.io/badge/PGMQ-1E293B?style=flat-square)
![Kysely](https://img.shields.io/badge/Kysely-1E293B?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-1E293B?style=flat-square&logo=pydantic&logoColor=E92063)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-1E293B?style=flat-square)
![RapidOCR](https://img.shields.io/badge/RapidOCR-1E293B?style=flat-square)

- Split a Node.js/Express API from a Python 3.12 AI worker using transactional PostgreSQL/PGMQ job queues and shared JSON Schema-generated TypeScript and Pydantic contracts.
- Added least-privilege DB boundaries with a restricted `ai_worker` role, short-lived signed attachment URLs, file-signature/SHA-256 verification, and AES-256-GCM encrypted OAuth refresh tokens with user-bound AAD.
- Built a three-stage human-approval workflow (extraction, record approval, explicit Google Calendar sync) with deterministic UUID-derived event IDs for idempotent retries, ETag conflict detection, deterministic date resolution, and unit + PostgreSQL integration tests.

### [FieldNote](https://github.com/JKR0805/FieldNote) | Multimodal Technical-Document Indexing & Query System

![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=FFD43B)
![FastAPI](https://img.shields.io/badge/FastAPI-1E293B?style=flat-square&logo=fastapi&logoColor=009688)
![Qdrant](https://img.shields.io/badge/Qdrant-1E293B?style=flat-square)
![ColQwen2](https://img.shields.io/badge/ColQwen2-1E293B?style=flat-square)
![BM25](https://img.shields.io/badge/BM25-1E293B?style=flat-square)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-1E293B?style=flat-square)
![Typer](https://img.shields.io/badge/Typer-1E293B?style=flat-square)
![LiteLLM](https://img.shields.io/badge/LiteLLM-1E293B?style=flat-square)

- Built a multi-index retrieval engine over 32 technical PDFs (4,739 pages) with SHA-256-verified resumable ingestion and 5 retrieval sources (BM25, dense, table BM25, caption dense, and Qdrant ColQwen2 multivector MaxSim) fused at page level via Reciprocal Rank Fusion.
- Hit 0.840 holdout Recall@1 (vs. 0.350 to 0.547 text baselines) and 86% vs. 68% human-judged correctness (+18 pp, 95% CI: +4 to +32 pp); decoupled ColQwen2 retrieval from Qwen2.5-VL generation under an 8 GB VRAM limit (3.9 GB visual vs. 200 MB combined text/table/caption indexes).
- Built a FastAPI service and Typer CLI with structured JSON output, citation-ID checks, abstention controls, and EvalForge integration for reproducible eval runs.

### [EvalForge](https://github.com/JKR0805/EvalForge) | Retrieval Evaluation & CI Regression-Testing Package

![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=FFD43B)
![Pydantic](https://img.shields.io/badge/Pydantic-1E293B?style=flat-square&logo=pydantic&logoColor=E92063)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1E293B?style=flat-square&logo=githubactions&logoColor=2088FF)
![ranx](https://img.shields.io/badge/ranx-1E293B?style=flat-square)
![pytrec_eval](https://img.shields.io/badge/pytrec__eval-1E293B?style=flat-square)

- Built a Python evaluation package and CLI using strict frozen Pydantic models and SHA-256 content-addressed run IDs (dataset, config, and Git commit hashes) to store per-query metrics, rankings, and latency.
- Added 10,000-resample paired bootstrap confidence intervals, sign-flip randomization tests, and category-level failure reports driving a GitHub Actions CI gate (`eval-gate.yml`).
- Calibrated CI gate thresholds via variance testing (<=3.3% false-fail rate, ~80% detection power for -0.09 nDCG@10 regressions on a 60-query dev set) and shipped typing metadata used directly by FieldNote.

### Other Projects

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[VJ Hackathon 2026 & CSI Platform](https://vnrvjietcsi.com/vjh)** | React, Vite, Node.js, PostgreSQL | Official VJ Hackathon 2026 website and on-day check-in (10,741 registrations and 2,000+ PPT submissions), plus the CSI VNRVJIET event platform, email automation, and admin tools. |
| **[IRONTRACK](https://github.com/JKR0805/GymTrackQR)** | React, Firebase, Firestore, Leaflet | Gym attendance app deployed in production for ~100 daily check-ins, with QR check-in, geofencing, and role-based dashboards for admins and members. |
| **[FictionOS](https://github.com/JKR0805/FictionOS)** | React, Vite, Node.js, Express, PostgreSQL | Full-stack serialized fiction app with author dashboards, a chapter reader, Firebase Auth, and automatic per-chapter reading progress tracking. |

---

## Skills

<div align="center">

<table width="100%">
<tr>
<td width="50%" valign="top" align="center">

<h4>Languages</h4>

<p>
  <img src="https://img.shields.io/badge/Java-1E293B?style=for-the-badge&logo=openjdk&logoColor=ED8B00" alt="Java" />
  <img src="https://img.shields.io/badge/C%2B%2B-1E293B?style=for-the-badge&logo=cplusplus&logoColor=659AD2" alt="C++" />
  <img src="https://img.shields.io/badge/Python-1E293B?style=for-the-badge&logo=python&logoColor=FFD43B" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-1E293B?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-1E293B?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/SQL-1E293B?style=for-the-badge" alt="SQL" />
</p>

</td>
<td width="50%" valign="top" align="center">

<h4>Backend &amp; APIs</h4>

<p>
  <img src="https://img.shields.io/badge/Node.js-1E293B?style=for-the-badge&logo=nodedotjs&logoColor=339933" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-1E293B?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/FastAPI-1E293B?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI" />
  <img src="https://img.shields.io/badge/REST%20APIs-1E293B?style=for-the-badge" alt="REST APIs" />
  <img src="https://img.shields.io/badge/Kysely-1E293B?style=for-the-badge" alt="Kysely" />
  <img src="https://img.shields.io/badge/Pydantic-1E293B?style=for-the-badge&logo=pydantic&logoColor=E92063" alt="Pydantic" />
  <img src="https://img.shields.io/badge/JSON%20Schema-1E293B?style=for-the-badge&logo=json&logoColor=white" alt="JSON Schema" />
</p>

</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">

<h4>Data &amp; Search</h4>

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-1E293B?style=for-the-badge&logo=postgresql&logoColor=60A5FA" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/PGMQ-1E293B?style=for-the-badge" alt="PGMQ" />
  <img src="https://img.shields.io/badge/Qdrant-1E293B?style=for-the-badge" alt="Qdrant" />
  <img src="https://img.shields.io/badge/SQLite-1E293B?style=for-the-badge&logo=sqlite&logoColor=38BDF8" alt="SQLite" />
  <img src="https://img.shields.io/badge/Supabase-1E293B?style=for-the-badge&logo=supabase&logoColor=3ECF8E" alt="Supabase" />
  <img src="https://img.shields.io/badge/BM25-1E293B?style=for-the-badge" alt="BM25" />
</p>

</td>
<td width="50%" valign="top" align="center">

<h4>Tools &amp; Frontend</h4>

<p>
  <img src="https://img.shields.io/badge/Docker-1E293B?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-1E293B?style=for-the-badge&logo=git&logoColor=F05032" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-1E293B?style=for-the-badge&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/React-1E293B?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-1E293B?style=for-the-badge&logo=vite&logoColor=646CFF" alt="Vite" />
</p>

</td>
</tr>
</table>

<p>
  <strong>CS Fundamentals:</strong> Data Structures &amp; Algorithms, Object-Oriented Design, Operating Systems, DBMS, Complexity Analysis
</p>

</div>

---

## Leadership

<table width="100%">
<tr>
<td width="72%" valign="top">
  <strong>Technical Head</strong> | Computer Society of India (CSI), VNRVJIET
</td>
<td width="28%" align="right" valign="top">
  <strong>2025 - Present</strong><br/>
  Hyderabad, India
</td>
</tr>
</table>

- Built the official [VJ Hackathon 2026](https://vnrvjietcsi.com/vjh) website and on-day check-in and meal ticketing system (10,741 registrations and 2,000+ PPT submissions via Unstop).
- Built and maintained the CSI VNRVJIET event platform with registration, payments, email automation, and admin tools for campus events.
- Handled technical planning, code reviews, and deployments, and ran workshops on DSA, RAG, and Git/GitHub.

---

## Publications, Patents & Achievements

- **Patent Application (Filed, 2026):** "System and Method for Machine Learning-Based Water Turbidity Estimation Using Adaptive Chemical Measurements and Uncertainty Assessment" (Patent Pending).
- **Book Chapter (Accepted, In Press, 2026):** Janaki Ram Kolluru et al., "Blockchain for Transparent and Traceable Agri-Food Supply Chains," in *Blockchain Beyond Cryptocurrency: Innovations and Applications*, Bentham Science Publishers, 2026.
- **1st Place, Project Contest (2025):** Won 1st Place at Convergence, VNRVJIET's annual technical symposium, out of 100+ competing teams.
- **DSA Training (2025):** Completed Data Structures & Algorithms coursework by Smart Interviews.

---

## Education

<table width="100%">
<tr>
<td width="72%" valign="top">
  <strong>B.Tech in Computer Science and Engineering (Data Science)</strong><br/>
  Vallurupalli Nageswara Rao Vignana Jyothi Institute of Engineering &amp; Technology (VNRVJIET), Hyderabad
</td>
<td width="28%" align="right" valign="top">
  <strong>2024 - 2028</strong><br/>
  CGPA: <strong>9.13 / 10</strong>
</td>
</tr>
</table>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,30:4f46e5,65:1e3a8a,100:0f172a&height=120&section=footer" width="100%" alt="Footer Banner" />

</div>
