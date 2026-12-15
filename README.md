<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0e7490,100:2563eb&height=190&section=header&text=Rajit%20Purviya&fontSize=50&fontColor=ffffff&fontAlignY=36&desc=Backend%20%E2%80%A2%20Distributed%20Systems%20%E2%80%A2%20Applied%20AI&descAlignY=58&descSize=18" width="100%" />

<a href="https://rajit-2003.github.io"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2DD4BF&center=true&vCenter=true&width=680&lines=Software+Engineer+%40+Shaadi.com;Building+LLM+%26+Vision-AI+pipelines;Go+%E2%80%A2+Kafka+%E2%80%A2+OpenSearch+%E2%80%A2+AWS;IIT+(BHU)+%E2%80%A2+Codeforces+Expert+%E2%80%A2+LeetCode+Knight" alt="Typing intro" /></a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-rajit--2003.github.io-0e7490?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rajit-2003.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rajit-singh-purviya/)
[![Resume](https://img.shields.io/badge/Résumé-Download-2563eb?style=for-the-badge&logo=readdotcv&logoColor=white)](https://rajit-2003.github.io/resume.pdf)
[![Email](https://img.shields.io/badge/Email-Say_hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rajitpurviya9@gmail.com)

<img src="https://komarev.com/ghpvc/?username=rajit-2003&color=0e7490&style=flat-square&label=Profile+views" alt="Profile views" />

</div>

---

## 👋 About Me

```yaml
name:      Rajit Purviya
role:      Software Engineer @ Shaadi.com (People Interactive)
education: B.Tech, Electrical Engineering — IIT (BHU) Varanasi (2022–2026)
focus:     [Backend Systems, Distributed Systems, Applied AI / LLM Pipelines]
building:  Go microservices, Kafka CDC pipelines, Vision-LLM document extraction
open_to:   Backend, distributed-systems and AI-infrastructure conversations
```

I like finding where the time or the errors *actually* go, then designing the smallest system that fixes it — whether that's a real-time search index or an LLM pipeline you can trust in production.

---

## 🤖 Applied AI

<table>
<tr>
<td width="55%" valign="top">

### 🧾 BioBytes — AI Biodata Extraction
**Hackfest 2026 · Python · Vision LLM**

Users upload biodatas as PDFs and photos — often **handwritten or multilingual**. BioBytes turns them into validated registration fields automatically.

- 🚦 **Gate** rejects non-biodata uploads before any expensive processing
- 👁️ **Vision LLM** extracts raw fields, including from handwriting
- 🔎 **Deterministic alias + fuzzy matching** maps values to what the form accepts
- ⚖️ **Constrained LLM judge** only breaks ties — cheaper and easier to trust

**Result → 97.9% field retention** on real-world biodatas, with output constrained to valid form values.

</td>
<td width="45%" valign="top">

```mermaid
flowchart TD
  A[📄 Upload<br/>PDF · JPG · PNG] --> B{🚦 Is it a biodata?}
  B -- no --> X[Reject early]
  B -- yes --> C[👁️ Vision LLM<br/>extract fields]
  C --> D[🔎 Fuzzy + alias<br/>normalise]
  D -- matched --> F[✅ Structured JSON]
  D -- ambiguous --> E[⚖️ LLM judge<br/>tie-break]
  E --> F
```

</td>
</tr>
</table>

**What I work with in AI:**

![OpenAI](https://img.shields.io/badge/GPT--5_Mini-412991?style=flat-square&logo=openai&logoColor=white)
![Vision LLMs](https://img.shields.io/badge/Vision_LLMs-0e7490?style=flat-square&logo=probot&logoColor=white)
![Structured Extraction](https://img.shields.io/badge/Structured_Extraction-2563eb?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-7c3aed?style=flat-square)
![OCR](https://img.shields.io/badge/OCR-0f766e?style=flat-square)
![LLM as Judge](https://img.shields.io/badge/LLM--as--Judge-b45309?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

> 🧭 **Also exploring:** natural-language querying over graph algorithms in [Metro Route Optimization](https://github.com/rajit-2003/Metro-Rail-Route-Optimization) — ask *"shortest path from A to D avoiding B"* and let an LLM drive Dijkstra.

---

## 🚀 Featured Projects

| Project | What it does | Stack | Links |
|:--|:--|:--|:--|
| 🔍 **Algoverse** | DSA search engine indexing **14K+ problems** from Codeforces, LeetCode and CodeChef, plus **9 interactive algorithm visualisations** (KMP, tries, binary search) | React · TypeScript · Python · Vercel · GitHub Actions | [**Live demo ↗**](https://rajit-2003.github.io/algoverse/) · [Source](https://github.com/rajit-2003/Algoverse-DSA-BASED-SEARCH-ENGINE-) |
| 🧊 **Rubik's Cube Solver** | Solves any scrambled cube with **IDA\*, A\* and IDDFS** guided by pattern-database heuristics | C++ · CMake | [**Live demo ↗**](https://rajit-2003.github.io/rubiks/) · [Source](https://github.com/rajit-2003/Rubrick_Cube_Solver) |
| 🎨 **Real-Time Whiteboard** | Shared drawing canvas for **50+ concurrent users** with **sub-second** Socket.IO sync | React · Node.js · Socket.IO · MongoDB · JWT | [**Live demo ↗**](https://rajit-2003.github.io/whiteboard/) · [Source](https://github.com/rajit-2003/Real_Time_WhiteBoard) |
| 🔄 **Contact View Microservice** | Replaced a **320+ table MySQL scan** with one indexed query over **400K+ docs** | Maxwell · Kafka · OpenSearch · Redis · Go | Production @ Shaadi.com |
| 🧾 **BioBytes** | Vision-LLM document intelligence with **97.9% field retention** | Python · Vision LLM · OCR | Hackfest 2026 |

<details>
<summary><b>🔄 How the Contact View CDC pipeline works</b></summary>
<br/>

```mermaid
flowchart LR
  A[(MySQL<br/>320+ tables)] -->|binlog| B[Maxwell CDC]
  B --> C[[Kafka<br/>change events]]
  C --> D[(OpenSearch<br/>400K+ docs)]
  D --> E[REST API + Redis]
```

Every row change is indexed in near real time — reads never touch the bucketed tables.

</details>

---

## 💼 Experience

**Software Engineer — People Interactive (Shaadi.com)** · *Jul 2026 – Present* · Mumbai
- 💰 Migrated production workloads from Intel EC2 to **AWS Graviton (ARM)** — **~20% infra cost savings**
- ⚡ Tuned queries and backend workflows — **35% faster APIs, 25% fewer errors**
- 🛠️ Built **Golang microservices** and the Contact View CDC pipeline; maintain **15+ REST APIs** across Node.js and Go
- 🔐 Moved service credentials into **AWS Secrets Manager** for safer rotation

**Software Engineer Intern — Ssquad Ventures** · *May 2025 – Jul 2025* · Mumbai
- Wrote **30+ REST APIs** for the Bidsyy app serving **1,000+ requests/day at ~200 ms** with 95%+ reliability
- Added JWT auth, OTP verification and location-based matching

---

## 📈 Engineering Impact

<div align="center">

| ⚡ 35% | 📉 25% | 💰 ~20% | 🔄 400K+ | 🤖 97.9% |
|:--:|:--:|:--:|:--:|:--:|
| faster API responses | fewer backend errors | infra cost saved (Graviton) | records indexed via Kafka CDC | AI field retention |

</div>

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=go,python,ts,js,cpp,nodejs,express,react,kafka&theme=dark" />
<br/>
<img src="https://skillicons.dev/icons?i=mysql,mongodb,redis,elasticsearch,aws,docker,githubactions,gitlab,linux&theme=dark" />

<br/>

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![ScyllaDB](https://img.shields.io/badge/ScyllaDB-6CD5E7?style=flat-square&logo=scylladb&logoColor=black)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![AWS Graviton](https://img.shields.io/badge/AWS_Graviton-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![CDC](https://img.shields.io/badge/Change_Data_Capture-0e7490?style=flat-square)
![Microservices](https://img.shields.io/badge/Microservices-2563eb?style=flat-square)

</div>

---

## 🏆 Competitive Programming

<div align="center">

[![Codeforces](https://img.shields.io/badge/Codeforces-Expert%20%7C%201620-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white)](https://codeforces.com/)
[![LeetCode](https://img.shields.io/badge/LeetCode-Knight%20%7C%201980-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/)
[![CodeChef](https://img.shields.io/badge/CodeChef-4%20Star-5B4638?style=for-the-badge&logo=codechef&logoColor=white)](https://www.codechef.com/)

**1,000+ DSA problems solved**

</div>

---

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=rajit-2003&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rajit-2003&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=rajit-2003&theme=tokyonight&hide_border=true" />

</div>

---

<div align="center">

### 🤝 Let's build something

Hiring for backend, distributed systems or AI infrastructure — or want to talk shop about **Kafka, search or LLM pipelines**? My inbox is open.

[![Portfolio](https://img.shields.io/badge/Visit_my_portfolio-0e7490?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rajit-2003.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rajit-singh-purviya/)

*"Building systems that scale, solving problems that matter."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:0e7490,100:0f172a&height=110&section=footer" width="100%" />

</div>
