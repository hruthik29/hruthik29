<a href="https://hruthik29.github.io/"><img src="img/banner.png" alt="Hruthik Narayan Sarva. Backend systems and AI infrastructure, measured to see if they work. Behind the name is a map of the storm drains under uptown Charlotte."></a>

# 💫 About Me

🔭 I'm building tools that check whether AI systems really work<br>
🎓 Completed a master's in computer science at UNC Charlotte<br>
💼 Before that, I spent more than three years building financial software in Java at SS&C Technologies<br>
👀 I'm looking for AI engineer, software engineer and full-stack roles<br>
💬 Ask me about Java backends, testing AI agents, or making language models run faster on a GPU<br>
⚡ Fun fact: the lines in the banner are the real storm drains under uptown Charlotte, from a dataset I built

## 🌐 Find Me

[![Portfolio](https://img.shields.io/badge/Portfolio-1f3bd6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://hruthik29.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge)](https://www.linkedin.com/in/hruthik-narayan/) [![Resume](https://img.shields.io/badge/Resume-ff3d8b?style=for-the-badge)](https://hruthik29.github.io/Hruthik-Narayan-Sarva-Resume.pdf)

# 🎯 What I Do

### 🤖 AI engineering
- **Agents and tools:** an [agent that waits for approval](https://github.com/hruthik29/ApprovalCodingAgent) before it changes a file or runs a command, and a [guard](https://github.com/hruthik29/MCPToolLock) for the tools agents use over MCP
- **Retrieval (RAG):** [search by keyword and by meaning with checked citations](https://github.com/hruthik29/CitedRAG), and at SS&C an assistant that searched more than 25 code repositories for over 40 engineers
- **Evaluation:** telling a [real quality drop from bad luck](https://github.com/hruthik29/EvalRegressionCheck), and catching [agents that fail silently](https://github.com/hruthik29/SilentAgentFailures)
- **Models:** a [compiler that makes language models run faster on a GPU](https://github.com/hruthik29/WebGPUCompiler), a graph neural network in PyTorch, and [demand forecasting](https://github.com/hruthik29/NYCTaxiForecast) with LightGBM and MLflow

### ⚙️ Software engineering
- **Correct under pressure:** [billing that stays exact](https://github.com/hruthik29/UsageBilling) when events arrive late, twice or at the same moment
- **Performance:** made fee calculations 27% faster at SS&C by profiling and tuning MySQL and PostgreSQL queries
- **Streaming data:** Kafka and Spark feeding [next-hour taxi forecasts](https://github.com/hruthik29/NYCTaxiForecast) for 263 New York zones, on replayed trips
- **Planning:** [scheduling robot arms in a cell therapy lab](https://github.com/hruthik29/LabRobotScheduler) with OR-Tools CP-SAT, and replanning when an instrument breaks
- **Testing:** 13 projects here run their automated tests on every push

### 🖥️ Full stack
- **Whole products:** [invoice checking](https://github.com/hruthik29/InvoiceMatching) in React, TypeScript, FastAPI and Postgres, with sign-in, roles, background jobs and an audit log
- **Java and React:** [therapist matching](https://github.com/hruthik29/TherapistMatching) with Spring Boot, a React front end and one Docker image
- **In production:** REST APIs and screens for an investment platform covering nine product types at SS&C

# 🚀 Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://hruthik29.github.io/WebGPUCompiler/"><img src="img/webgpu-llm-compiler.png" alt="Speed on one GPU: 117 tokens a second with one kernel per operation, 836 with the version the search found"></a>
<h3>WebGPU LLM Compiler</h3>
<p>Turns a language model into GPU code, then tries hundreds of versions on your graphics card and keeps the fastest. <b>3.3 to 7.1 times faster</b> than one simple kernel per operation.</p>
<p><a href="https://hruthik29.github.io/WebGPUCompiler/">Try it</a> · <a href="https://github.com/hruthik29/WebGPUCompiler">Code</a> · TypeScript, WebGPU</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/hruthik29/InvoiceMatching"><img src="img/invoice-review.png" alt="An invoice that bills for 24 boxes when 18 arrived, so you owe $640.07 and not $721.15"></a>
<h3>Invoice Matching</h3>
<p>Reads a supplier's invoice, compares it with what was ordered and delivered, and shows what you really owe. AI finds the values, plain code checks them, and a person approves.</p>
<p><a href="https://github.com/hruthik29/InvoiceMatching">Code</a> · Python, FastAPI, Postgres, React</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hruthik29.github.io/OutageRootCause/"><img src="img/outage-root-cause.png" alt="Four services during an outage, with checkoutservice marked as the one that broke"></a>
<h3>Outage Root Cause</h3>
<p>When one service breaks, its neighbours spike too. This finds the one that really broke: <b>93% right first time</b> on 270 recorded outages it hadn't seen, against 76% for blaming the biggest spike.</p>
<p><a href="https://hruthik29.github.io/OutageRootCause/">Try it</a> · <a href="https://github.com/hruthik29/OutageRootCause">Code</a> · Python</p>
</td>
<td width="50%" valign="top">
<a href="https://hruthik29.github.io/VoiceAgentTiming/"><img src="img/voice-agent-timing.png" alt="A phone call timeline with the moments where the voice agent interrupted or replied late"></a>
<h3>Voice Agent Timing</h3>
<p>Listens to a call and marks where the voice agent interrupts, replies late or won't stop talking. On clean lines, reply times are typically within <b>9 ms</b>.</p>
<p><a href="https://hruthik29.github.io/VoiceAgentTiming/">Try it</a> · <a href="https://github.com/hruthik29/VoiceAgentTiming">Code</a> · TypeScript</p>
</td>
</tr>
</table>

Each README says how the numbers were measured and where the project falls short.

## 🧰 More Projects

| Project | What it does | Built with |
|---|---|---|
| [Lab Robot Scheduler](https://github.com/hruthik29/LabRobotScheduler) · [demo](https://hruthik29.github.io/LabRobotScheduler/) | Plans robot arms moving living cells between lab instruments, and replans when one breaks | Python, OR-Tools |
| [Usage Billing](https://github.com/hruthik29/UsageBilling) · [demo](https://hruthik29.github.io/UsageBilling/) | Bills that stay right when usage data is late or repeated | Java, Spring Boot, Postgres |
| [Silent Agent Failures](https://github.com/hruthik29/SilentAgentFailures) · [demo](https://hruthik29.github.io/SilentAgentFailures/) | Finds AI agent runs that failed without saying so | Python |
| [Eval Regression Check](https://github.com/hruthik29/EvalRegressionCheck) · [demo](https://hruthik29.github.io/EvalRegressionCheck/) | Tells a real drop in an AI test score from bad luck | TypeScript |
| [MCP Tool Lock](https://github.com/hruthik29/MCPToolLock) · [demo](https://hruthik29.github.io/MCPToolLock/) | Blocks AI agent tools that change after you approve them | TypeScript |
| [NYC Taxi Forecast](https://github.com/hruthik29/NYCTaxiForecast) | Predicts taxi demand across New York for the next hour | Kafka, Spark, LightGBM |
| [Approval Coding Agent](https://github.com/hruthik29/ApprovalCodingAgent) | A coding agent that can't act until you approve that exact change | Python, SQLite |
| [Cited RAG](https://github.com/hruthik29/CitedRAG) | Answers from your documents, or not at all without a source | Python, FastAPI |
| [Therapist Matching](https://github.com/hruthik29/TherapistMatching) | Matches with a score you can check, on fictional data | Java, Postgres, React |

**With a team:** [GEM-X Motion Service](https://github.com/hruthik29/GemX) turns a video into a moving 3D skeleton ([demo](https://huggingface.co/spaces/jyomasina/gemx-motion-service)), and [Dental Demand Platform](https://github.com/hruthik29/DentalDemand) ranks US counties by dental care need ([demo](https://dentaldemandplatformteam19.streamlit.app)).

# 💻 Tech Stack

**Languages**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)

**AI engineering**<br>
![AI agents](https://img.shields.io/badge/AI%20agents-1f3bd6?style=for-the-badge) ![RAG](https://img.shields.io/badge/RAG-1f3bd6?style=for-the-badge) ![LLM evaluation](https://img.shields.io/badge/LLM%20evaluation-1f3bd6?style=for-the-badge) ![Vector search](https://img.shields.io/badge/Vector%20search-1f3bd6?style=for-the-badge) ![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white) ![Gemini API](https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B4A?style=for-the-badge) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=for-the-badge) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=mediapipe&logoColor=white) ![WebGPU](https://img.shields.io/badge/WebGPU-005A9C?style=for-the-badge&logo=webgpu&logoColor=white)

**Backend**<br>
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-455A64?style=for-the-badge) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white) ![Distributed systems](https://img.shields.io/badge/Distributed%20systems-455A64?style=for-the-badge)

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**Databases and data**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=for-the-badge&logo=apachecassandra&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Spark](https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Cloud, delivery and testing**<br>
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-333333?style=for-the-badge&logo=linux&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=for-the-badge&logo=junit5&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)

# 📊 Most Used Languages

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=hruthik29&layout=compact&langs_count=4&hide=html%2Ccss%2Cjupyter%20notebook%2Castro&hide_title=true&card_width=420&theme=tokyonight">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=hruthik29&layout=compact&langs_count=4&hide=html%2Ccss%2Cjupyter%20notebook%2Castro&hide_title=true&card_width=420&theme=default" alt="Most used languages: Python, TypeScript, JavaScript and Java">
</picture>

# 💼 Experience

**AI Research Engineer, UNC Charlotte** · Sep 2025 to Dec 2026<br>
Built APIs that answer plain-language questions about datasets, and trained a graph neural network on storm drain networks with more than 200,000 segments. The banner above is drawn from that data, published as [DeepPipe](https://github.com/hruthik29/DeepPipe).

**Senior Software Engineer, SS&C Technologies** · Apr 2024 to Aug 2025<br>
Built a Java and Spring Boot fee engine that handles more than 100,000 transactions a run, and made its calculations 27% faster.

**Software Engineer, SS&C Technologies** · Mar 2022 to Mar 2024<br>
Built an AI assistant that explains code to more than 40 engineers, and automated over 100 regression tests.

**Education:** M.S. Computer Science, UNC Charlotte, 2026. B.Tech. Computer Science and Engineering, Malla Reddy Engineering College, 2022.

### ✍️ Random Dev Quote

![A random quote about programming](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight)
