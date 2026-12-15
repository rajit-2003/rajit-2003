<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0e7490,100:2563eb&height=200&section=header&text=Rajit%20Purviya&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Backend%20%E2%80%A2%20Distributed%20Systems%20%E2%80%A2%20AI%20Infrastructure&descAlignY=58&descSize=18&animation=fadeIn" width="100%" />

<a href="https://rajit-2003.github.io"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2DD4BF&center=true&vCenter=true&width=700&lines=Software+Engineer+%40+Shaadi.com;Go+%E2%80%A2+Kafka+%E2%80%A2+OpenSearch+%E2%80%A2+AWS;Now+building%3A+RAG%2C+LLM+gateways+%26+AI+agents;IIT+(BHU)+%E2%80%A2+Codeforces+Expert+%E2%80%A2+LeetCode+Knight" alt="Typing intro" /></a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-rajit--2003.github.io-0e7490?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rajit-2003.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rajit-singh-purviya/)
[![Resume](https://img.shields.io/badge/Résumé-Download-2563eb?style=for-the-badge&logo=readdotcv&logoColor=white)](https://rajit-2003.github.io/resume.pdf)
[![Email](https://img.shields.io/badge/Email-Say_hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rajitpurviya9@gmail.com)

<img src="https://komarev.com/ghpvc/?username=rajit-2003&color=0e7490&style=flat-square&label=Profile+views" alt="Profile views" />

</div>

---

## 👋 About Me

<img align="right" width="300" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rajit-2003&layout=donut&theme=tokyonight&hide_border=true&langs_count=6" />

```yaml
name:      Rajit Purviya
role:      Software Engineer @ Shaadi.com
education: B.Tech EE — IIT (BHU) Varanasi
building:  Go microservices, Kafka CDC pipelines
learning:  RAG, LLM serving, AI agents
open_to:   Backend & AI-infra roles
```

I like finding where the time or the errors *actually* go, then designing the smallest system that fixes it.

- ⚙️ Production backend: **Go, Node.js, Kafka, OpenSearch, Redis, AWS**
- 🏗️ Into **system design**, distributed systems and reliability
- 🤖 Now applying that to **AI infrastructure** — retrieval, LLM serving and agents
- 🧠 **Codeforces Expert · LeetCode Knight · CodeChef 4★**

<br clear="right"/>

---

## 🚀 Featured Projects

<div align="center">

<a href="https://github.com/rajit-2003/Algoverse-DSA-BASED-SEARCH-ENGINE-"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=rajit-2003&repo=Algoverse-DSA-BASED-SEARCH-ENGINE-&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/rajit-2003/Real_Time_WhiteBoard"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=rajit-2003&repo=Real_Time_WhiteBoard&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/rajit-2003/Rubrick_Cube_Solver"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=rajit-2003&repo=Rubrick_Cube_Solver&theme=tokyonight&hide_border=true" /></a>
<a href="https://github.com/rajit-2003/Metro-Rail-Route-Optimization"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=rajit-2003&repo=Metro-Rail-Route-Optimization&theme=tokyonight&hide_border=true" /></a>

</div>

| Project | Highlights | Try it |
|:--|:--|:--:|
| 🔍 **Algoverse** | Indexes **14K+ problems** from Codeforces, LeetCode & CodeChef · **9 interactive algorithm visualisations** · GitHub Actions keeps data fresh | [![Live](https://img.shields.io/badge/Live_demo-2DD4BF?style=flat-square&logo=vercel&logoColor=black)](https://rajit-2003.github.io/algoverse/) |
| 🧊 **Rubik's Cube Solver** | **IDA\*, A\*, IDDFS** with pattern-database heuristics · solves any scramble | [![Live](https://img.shields.io/badge/Live_demo-2DD4BF?style=flat-square&logo=githubpages&logoColor=black)](https://rajit-2003.github.io/rubiks/) |
| 🎨 **Real-Time Whiteboard** | **50+ concurrent users** · **sub-second** Socket.IO sync · JWT auth | [![Live](https://img.shields.io/badge/Live_demo-2DD4BF?style=flat-square&logo=socketdotio&logoColor=black)](https://rajit-2003.github.io/whiteboard/) |
| 🚇 **Metro Route Optimization** | Dijkstra-based route planner with an interactive graph view and LLM-powered natural-language queries | [![Code](https://img.shields.io/badge/Source-2563eb?style=flat-square&logo=github&logoColor=white)](https://github.com/rajit-2003/Metro-Rail-Route-Optimization) |

### 🔄 In production — Contact View Microservice @ Shaadi.com

Replaced a **320+ table MySQL scan** with **one indexed query** over **400K+ documents**, updated in near real time.

```mermaid
flowchart LR
  A[("MySQL: 320+ bucketed tables")] -->|binlog| B["Maxwell CDC"]
  B --> C["Kafka change events"]
  C --> D[("OpenSearch: 400K+ docs")]
  D --> E["Go REST API"]
  F[("Redis hot cache")] --- E
  E --> G["Profile enrichment"]
```

---

## 🧪 AI Lab — What I'm Building Next

> Backend engineer moving into **AI infrastructure**. Each project below reuses what I already run in production — Go, Kafka, OpenSearch, Redis — and adds the AI layer on top.

| | Project | What it will do | Stack | Status |
|:--:|:--|:--|:--|:--:|
| 🛡️ | **LLM Gateway** | One Go endpoint in front of many model providers: auth, rate limits, semantic caching, automatic fallback, cost tracking | Go · Redis · Kafka · OpenAI / Anthropic / Ollama | ![In progress](https://img.shields.io/badge/In_progress-F59E0B?style=flat-square) |
| 📚 | **DocuMind** | RAG search over engineering docs and runbooks — hybrid BM25 + vector retrieval with cited answers | Python · OpenSearch k-NN · Embeddings · FastAPI | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |
| 🧭 | **Algoverse AI Tutor** | Semantic problem search and hints for Algoverse — "find problems like this one" using embeddings | TypeScript · Embeddings · pgvector | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |
| 🚨 | **Incident Copilot** | An agent that reads Kafka error streams, groups similar failures and drafts a root-cause summary | Go · Kafka · LLM tool-calling | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |

<details open>
<summary><b>🛡️ LLM Gateway — architecture</b></summary>
<br/>

```mermaid
flowchart LR
  U["Client apps"] --> G["Go LLM Gateway"]
  G --> AU["Auth + rate limiter"]
  G --> SC[("Redis semantic cache")]
  G --> RT{"Router + fallback"}
  RT --> P1["OpenAI"]
  RT --> P2["Anthropic"]
  RT --> P3["Local model via Ollama"]
  G --> K["Kafka usage events"]
  K --> M[("Cost and latency metrics")]
```

</details>

<details>
<summary><b>📚 DocuMind — RAG pipeline</b></summary>
<br/>

```mermaid
flowchart LR
  D["Docs and runbooks"] --> CH["Chunk + embed"]
  CH --> OS[("OpenSearch: BM25 + k-NN")]
  Q["User question"] --> RET["Hybrid retrieval"]
  OS --> RET
  RET --> RR["Re-rank top chunks"]
  RR --> LLM["LLM answer with citations"]
```

</details>

### 🗺️ Learning roadmap

```mermaid
flowchart LR
  A["Embeddings and vector search"] --> B["RAG: retrieval, re-ranking, evals"]
  B --> C["LLM serving: caching, routing, cost"]
  C --> D["Agents: tool-calling, guardrails"]
  D --> E["Production AI infra at scale"]
```

---

## 💼 Experience

<table>
<tr>
<td width="50%" valign="top">

**🏢 Software Engineer**<br/>
**People Interactive (Shaadi.com)** · Mumbai<br/>
*Jul 2026 – Present*

- 💰 **~20% infra cost cut** — EC2 → AWS Graviton (ARM)
- ⚡ **35% faster APIs, 25% fewer errors**
- 🛠️ Go microservices + Kafka CDC pipeline
- 🔐 Secrets moved to AWS Secrets Manager
- 📦 Own **15+ REST APIs**, fixed **40+ prod issues**

</td>
<td width="50%" valign="top">

**🚀 Software Engineer Intern**<br/>
**Ssquad Ventures** · Mumbai<br/>
*May 2025 – Jul 2025*

- 🔌 **30+ REST APIs** for the Bidsyy app
- 📈 **1,000+ req/day at ~200 ms**, 95%+ reliability
- 🔑 JWT auth, OTP verification
- 📍 Location-based matching — **35% more efficient**

</td>
</tr>
</table>

---

## 📈 Engineering Impact

<div align="center">

| ⚡ **35%** | 📉 **25%** | 💰 **~20%** | 🔄 **400K+** | 🛠️ **15+** | 🐞 **40+** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| faster APIs | fewer errors | infra cost saved | docs indexed via CDC | REST APIs owned | prod issues fixed |

</div>

---

## 🛠️ Tech Stack

<div align="center">

**Languages & Backend**<br/>
<img src="https://skillicons.dev/icons?i=go,python,ts,js,cpp,nodejs,express,flask,react&theme=dark" />

**Data, Cloud & DevOps**<br/>
<img src="https://skillicons.dev/icons?i=kafka,mysql,mongodb,redis,elasticsearch,aws,docker,githubactions,linux&theme=dark" />

**AI — learning & building**<br/>
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Vector Search](https://img.shields.io/badge/Vector_Search-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)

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

## 📊 GitHub Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=rajit-2003&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&include_all_commits=true&count_private=true" />
<img height="170" src="https://streak-stats.demolab.com?user=rajit-2003&theme=tokyonight&hide_border=true" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=rajit-2003&theme=tokyo-night&hide_border=true&area=true" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rajit-2003/rajit-2003/output/github-snake-dark.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/rajit-2003/rajit-2003/output/github-snake.svg" />
</picture>

</div>

---

<div align="center">

### 🤝 Let's build something

Hiring for **backend, distributed systems or AI infrastructure** — or want to talk shop about **Kafka, search or LLM serving**? My inbox is open.

[![Portfolio](https://img.shields.io/badge/Visit_my_portfolio-0e7490?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rajit-2003.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rajit-singh-purviya/)

*"Building systems that scale, solving problems that matter."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:0e7490,100:0f172a&height=120&section=footer" width="100%" />

</div>
