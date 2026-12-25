<!-- Profile README for github.com/bigmohyy -->

<div align="center">

<img src="banner.svg" width="100%" alt="Mostafa Mohie Aldein, Backend &amp; AI Engineer" />

<a href="https://github.com/bigmohyy">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=900&color=00ADD8&center=true&vCenter=true&width=720&lines=Backend+engineer+building+scalable%2C+reliable+systems.;I+build+backends+that+don't+double-book+seats.;Backends+that+stay+correct+under+heavy+traffic.;I+build+AI+agents+that+plug+into+real+backends.;Agentic+AI+with+LangChain%2C+CrewAI+%26+MCP;Computer+Engineering+%40+Cairo+University+'25" alt="Typing intro" />
</a>

<br/>

<a href="https://bigmohyy.github.io"><img src="https://img.shields.io/badge/Portfolio-00ADD8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/mostafamohyy"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mostafamohiealdein@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://leetcode.com/u/mostafamohyy"><img src="https://img.shields.io/badge/LeetCode-200%2B_solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>

</div>

---

### `$ curl -s localhost:8080/v1/me | jq`

```json
{
  "name": "Mostafa Mohie Aldein",
  "role": "Backend & AI Engineer",
  "location": "Giza, Egypt",
  "education": "B.Eng. Computer Engineering, Cairo University (2025)",
  "background": ["AI engineering intern", "Software engineering intern", "Technology consultant"],
  "focus": "backend + AI built on top",
  "website": "bigmohyy.github.io",
  "open_to": "software and AI engineering roles"
}
```

---

### 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### 🎟️ [Ticketsmaster](https://github.com/bigmohyy/ticketsmaster-clone)
**Ticket-booking backend** &nbsp;·&nbsp; `Go` `PostgreSQL` `Redis` `Docker`

A Ticketmaster-style system with an API server and a background worker. It uses
row locking and seat holds that expire, so two users can never book the same seat,
and falls back to PostgreSQL when Redis is down. Its security (argon2id hashing,
CSRF checks, login lockouts) comes straight from my application-security consulting work.

<sub>👤 Solo project &nbsp;·&nbsp; 🧪 930+ tests</sub>

</td>
<td width="50%" valign="top">

#### 📈 [NileVest](https://github.com/fouda19/Investment_agent_app)
**AI investment advisor for the Egyptian Exchange** &nbsp;·&nbsp; `LangGraph` `FastAPI` `ChromaDB`

Multi-agent planner and stock analyzer, with RAG over investing books and market
analyses, served to a React Native app.

<sub>🏆 Digitopia: top 25 of ~500 teams &nbsp;·&nbsp; 👤 Built the agents, RAG and API</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 𓂀 [Pharaoh QA](https://github.com/bigmohyy/pharaoh-qa)
**Question answering over historical texts** &nbsp;·&nbsp; `PyTorch` `Transformers` `FAISS`

Span-based NER that fuses DistilBERT, FastText and gazetteer features, BM25 + FAISS
retrieval, and T5 answer generation. Benchmarked against BiLSTM-CRF, Random Forest and SVM.

<sub>🎓 Graduation project &nbsp;·&nbsp; 👤 Built the NER models and QA chatbot &nbsp;·&nbsp; 📱 <a href="https://github.com/Malakyasser8/GP-Application">team app</a></sub>

</td>
<td width="50%" valign="top">

#### ⚽ [More than a Hack 2027](https://github.com/MohamedBadr-14/more-than-a-hack-2027)
**Ball possession from tracking data** &nbsp;·&nbsp; `Python`

Barça Innovation Hub × Metrica Sports challenge: for every frame of a LaLiga match, work out
which team has the ball. Uses distance, relative speed and the nearest opponent, and tells real
receptions apart from deflections and duels.

<sub>🏆 Top 30% of teams in Phase 1</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛡️ [Ransomware Detection](https://github.com/MohamedSobh032/Crypto-Ransomware-Antimalware)
**ML antimalware for executables** &nbsp;·&nbsp; `Python` `scikit-learn`

Pulls entropy, API-call and structure features from PE files and classifies them
with an ensemble model. Part of a full ransomware attack and defense simulation.

<sub>🎯 93% on the test set &nbsp;·&nbsp; 👤 Built the detection module</sub>

</td>
<td width="50%" valign="top">

#### 🔴 [Reddit Clone](https://github.com/a0uda/Reddit-CP)
**Cross-platform Reddit app** &nbsp;·&nbsp; `Flutter` `Dart` `REST`

Team-built Reddit replica working against a real backend API.

<sub>👤 Built the community pages, community creation and all moderator tools</sub>

</td>
</tr>
</table>

<details>
<summary><b>📂 More projects</b></summary>
<br/>

| Project | What it is | Stack | My part |
|---|---|---|---|
| [Ehgez](https://github.com/AKhaled22/Consultation-Project/tree/development) | Ticket reservation website for Egyptian Premier League matches, with admin, manager, fan and guest roles | `Node.js` `Express` `MongoDB` `React` | Built the admin side: the admin API and the admin dashboard (approving, searching and deleting users) |
| [Google Docs Clone](https://github.com/fouda19/Googledocx) | Real-time collaborative editor: several people edit one document at once, synced over WebSockets | `Java` `Spring Boot` `WebSockets` `React` | Built the login and sign-up flow |
| [Ehgezly](https://github.com/youssefsaher26/Ehgezly) | Desktop app for booking sports courts, trainers and tournaments, with admin, manager, trainer and player roles and reports | `C#` `WinForms` `SQL Server` | Built the whole app |
| [OS Scheduler](https://github.com/mohamed-ayman-28/OSProject) | Process scheduler simulation in C, using IPC and a simulated clock | `C` `Linux` | Wrote the SJF, HPF and Round Robin schedulers |
| [Pizza Ordering NLP](https://github.com/Malakyasser8/Pizza-Ordering-System-NLP) | Turns natural-language pizza orders into structured orders | `Python` `NLP` | Team member |

</details>

---

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,python,cpp,java,js,postgres,redis,mongodb,docker,linux,git&perline=11" alt="Languages and backend" />
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,nodejs,spring,react,flutter,pytorch&perline=6" alt="Frameworks" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square" alt="CrewAI" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/RAG-ChromaDB_%7C_FAISS-6E40C9?style=flat-square" alt="RAG" />
</p>

---

### 🏅 Highlights

- 🏆 **Digitopia national competition (MCIT):** reached the round before the final with NileVest (top 25 of ~500 teams)
- ⚽ **More than a Hack 2027 (Barça × Metrica Sports):** ranked in the top 30% of teams in Phase 1
- 🧩 **200+ LeetCode problems** solved in C++
- 🤖 **AI Engineering intern at Advansys:** built the reasoning step of a multi-agent hiring platform (CrewAI, Gemini, Llama)

<div align="center">
  <br/>
  <img src="https://leetcard.jacoblin.cool/mostafamohyy?theme=dark&font=Fira%20Code&border=0&radius=12" alt="LeetCode stats" />
</div>

<p align="center">🌐 See everything, with 3D project demos, at <a href="https://bigmohyy.github.io"><b>bigmohyy.github.io</b></a></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ADD8,50:1c2541,100:0b132b&height=110&section=footer" width="100%" alt="" />
