<!-- ═══════════════════════════════  HEADER  ═══════════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=220&section=header&text=Arin%20Paul&fontSize=70&fontColor=ffffff&fontAlignY=38&desc=Passionately%20Curious%20%E2%80%A2%20ML%20%2B%20Software%20Engineer&descAlignY=60&descSize=18&animation=fadeIn" alt="Arin Paul" width="100%"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=800&color=A78BFA&center=true&vCenter=true&multiline=false&width=720&height=45&lines=MS+Applied+Data+Science+%40+USC+%E2%80%A2+4.00+GPA;Ex-Software+Engineer+%40+Moneyview;Building+RAG+%26+Multimodal+AI+Systems;Distributed+Search+%E2%80%A2+LLM+Inference+%E2%80%A2+Cloud+Infra" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/paul-arin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:arinpaul56@gmail.com?subject=Hi%20Arin"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://arinpaul.github.io/portfolio-website/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://github.com/ArinPaul/ArinPaul/blob/main/Arin_Paul_Resume.pdf"><img src="https://img.shields.io/badge/Resume-111827?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume"/></a>
  <a href="https://www.instagram.com/_arin.paul_/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ArinPaul&label=Profile%20views&color=7c3aed&style=flat-square" alt="Profile views"/>
  <img src="https://img.shields.io/badge/📍-Los%20Angeles%2C%20CA-302b63?style=flat-square" alt="Location"/>
  <img src="https://img.shields.io/badge/Open%20to-ML%20%2F%20AI%20Engineering%20Roles-22c55e?style=flat-square" alt="Open to work"/>
</p>

<br/>

<!-- ═══════════════════════════════  ABOUT  ═══════════════════════════════ -->
## <img src="https://media.giphy.com/media/hvRJCLFzcasrR4ia7z/giphy.gif" width="28"/> &nbsp;`whoami`

<table>
<tr>
<td width="58%" valign="top">

```python
class ArinPaul:
    """Engineer who ships ML to production — and the infra under it."""

    location   = "Los Angeles, CA 🌴"
    education  = {
        "USC":  "MS Applied Data Science · 4.00/4.00 · '27",
        "VIT":  "B.Tech ECE · 9.25/10 · '22",
    }
    current    = "Research Assistant @ USC — uncertainty in CNN embeddings"
    previously = "SWE @ Moneyview — 3 yrs of cloud, k8s & APIs at scale"

    focus = [
        "LLMs & RAG", "DevOps", "Information Retrieval",
        "Software Engineering", "Distributed Systems", "Data Science", 
    ]

    def goal_2026(self):
        return "Contribute novel research ideas in NLP 🧠"

    def fun_fact(self):
        return "I love meeting new people and travelling ✈️"
```

</td>
<td width="42%" valign="top">

**🔭 &nbsp;Right now**
<br/>Researching distribution shift in medical-imaging embeddings with Wasserstein maps & MC Dropout.

**🌱 &nbsp;Forte**
<br/>ML · NLP · LLMs · Inference · DevOps

**👯 &nbsp;Let's collaborate**
<br/>Research scientists, data scientists & ML engineers — ping me!

**🧗 &nbsp;Philosophy**
<br/>Explore new paths. Push the limits. Measure everything.

**💬 &nbsp;Ask me about**
<br/>RAG pipelines, search engines, Kubernetes migrations, or the best food in LA.

</td>
</tr>
</table>

<!-- ═══════════════════════════════  EXPERIENCE  ═══════════════════════════════ -->
## 🛤️ &nbsp;Journey

```diff
@@ 2026 — now  ·  Research Assistant · University of Southern California @@
+ MobileNetV2 transfer learning for dry-eye classification → 80.9% test accuracy
+ PCA · GMMs · Wasserstein distance on 1,280-D CNN embeddings
+ MC Dropout + 7×7 Wasserstein maps → local shifts up to 6× the global gap

@@ 2024 — 2025  ·  Senior Software Engineer · Moneyview @@
+ Architected InfraPilot: self-service AWS via Terraform modules (−65% turnaround)
+ Migrated 15 microservices EC2 → Kubernetes/Helm (+40% scalability, −30% deploy time)
+ Fault-tolerant MIS framework on SQS + Lambda, 1M+ records/month

@@ 2022 — 2024  ·  Software Engineer · Moneyview @@
+ REST APIs serving 400M+ requests/month with 50% lower latency
+ Serverless SMS pipeline (Kinesis · Lambda · DynamoDB) at 7M msgs/hour
+ On-prem → DynamoDB & S3 migration, −40% infra cost

@@ 2022  ·  Software Engineer Intern · Moneyview @@
+ Circuit breakers + JVM diagnostics (Prometheus, Datadog) for 99.9% reliability
```

<!-- ═══════════════════════════════  PROJECTS  ═══════════════════════════════ -->
## 🚀 &nbsp;Featured Builds

<table>
<tr>
<td width="33%" valign="top">

### 🧭 [Nexus](https://github.com/ArinPaul/Nexus)
<sub>`Python` `gRPC` `BM25` `MiniLM` `FAISS`</sub>

Distributed search engine that combines keyword and semantic ranking across replicated shards. On **300 held-out SciFact queries**, hybrid search improved nDCG@10 from **0.662 to 0.711** over BM25 alone.

[Try the search demo](https://arinpaul56-nexus-search.static.hf.space/#search)

</td>
<td width="33%" valign="top">

### 📚 [Veritas](https://github.com/ArinPaul/Veritas)
<sub>`MiniLM` `DeBERTa` `FastAPI` `MLflow`</sub>

Checks scientific claims against **5,183 abstracts**. Shows which sentences support or contradict each claim, reports confidence scores, and flags uncertain cases for human review.

[Explore nine examples](https://arinpaul.github.io/Veritas/)

</td>
<td width="33%" valign="top">

### 📈 [CausalIQ](https://github.com/ArinPaul/CausalIQ)
<sub>`Python` `PostgreSQL` `FastAPI` `Causal Forests`</sub>

Turns A/B test results into targeting decisions. With a budget to email **20% of customers**, the retail case study found no clear advantage for personalized targeting over random selection.

[Explore the case study](https://arinpaul.github.io/CausalIQ/#value)

</td>
</tr>
<tr>
<td colspan="3" valign="top">

### 🛡️ [TrojanPulse](https://github.com/riajha-usc/TrojanPulse)
<sub>`React` `TypeScript` `Leaflet` `FastAPI` `WebSockets` `OSMnx` `scikit-learn` `Whisper`</sub>

Peer-safety app for late-night walks at USC, built at the AI@USC hackathon. Safest-vs-fastest routing on the OpenStreetMap street graph, walking pods, and a hands-free voice trigger.

I built the **Campus Pulse** dashboard (live alerts, anonymized demand heatmap, ride-demand forecast) and the shared real-time WebSocket layer.

</td>
</tr>
</table>

<!-- ═══════════════════════════════  SKILLS  ═══════════════════════════════ -->
## 🧰 &nbsp;Tech Arsenal

<table>
<tr>
<td align="center" width="170"><b>💻 Languages</b></td>
<td>
  <img src="https://skillicons.dev/icons?i=py,java,cpp,c,postgres,js,bash&theme=dark&perline=10" alt="Languages"/>
  <br/><sub>Python · Java · C/C++ · SQL · JavaScript · Bash</sub>
</td>
</tr>
<tr>
<td align="center"><b>🧠 ML & AI</b></td>
<td>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=dark" alt="ML"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" height="40"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" height="40"/>
  <br/><sub>Deep Learning · NLP · LLM Fine-Tuning · RAG · Embeddings · Vector Search</sub>
</td>
</tr>
<tr>
<td align="center"><b>⚙️ Backend & DBs</b></td>
<td>
  <img src="https://skillicons.dev/icons?i=spring,fastapi,postgres,mongodb,redis,dynamodb&theme=dark" alt="Backend"/>
  <br/><sub>Spring Boot · FastAPI · Microservices · PostgreSQL · MongoDB · Redis</sub>
</td>
</tr>
<tr>
<td align="center"><b>☁️ Cloud & DevOps</b></td>
<td>
  <img src="https://skillicons.dev/icons?i=aws,azure,linux,docker,kubernetes,terraform,jenkins,gitlab,prometheus,githubactions&theme=dark" alt="Cloud"/>
  <br/>
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/>
  <img src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/>
  <img src="https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
</td>
</tr>
<tr>
<td align="center"><b>🌊 Distributed & Data</b></td>
<td>
  <img src="https://skillicons.dev/icons?i=kafka&theme=dark" alt="Kafka"/>
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" height="40"/>
  <img src="https://img.shields.io/badge/Hadoop-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black" height="40"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" height="40"/>
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" height="40"/>
  <br/><sub>Spark · PySpark · Kafka · Hadoop · Airflow · Databricks</sub>
</td>
</tr>
<tr>
<td align="center"><b>🛠️ Dev Tools</b></td>
<td>
  <img src="https://skillicons.dev/icons?i=git,postman,idea,vscode&theme=dark" alt="Tools"/>
  <br/>
  <img src="https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub%20Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
</td>
</tr>
</table>

<!-- ═══════════════════════════════  STATS  ═══════════════════════════════ -->
## 📊 &nbsp;GitHub Activity

<p align="center">
  <img height="170" align="top" src="https://github-readme-stats-sumanth-talluri.vercel.app/api/top-langs/?username=ArinPaul&layout=compact&hide_border=true&border_radius=10&theme=tokyonight&bg_color=0f0c29&title_color=a78bfa" alt="Top languages"/>
  &nbsp;
  <img height="170" align="top" src="https://streak-stats.demolab.com?user=ArinPaul&theme=tokyonight&hide_border=true&border_radius=10&background=0f0c29&ring=A78BFA&fire=F472B6&currStreakLabel=A78BFA" alt="GitHub streak"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ArinPaul/ArinPaul/output/github-contribution-grid-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ArinPaul/ArinPaul/output/github-contribution-grid-snake.svg"/>
    <img src="https://raw.githubusercontent.com/ArinPaul/ArinPaul/output/github-contribution-grid-snake.svg" alt="Contribution snake"/>
  </picture>
</p>

<!-- ═══════════════════════════════  FOOTER  ═══════════════════════════════ -->
<p align="center">
  <i>“The important thing is not to stop questioning. Curiosity has its own reason for existing.”</i> — Einstein
</p>

<h3 align="center">If something here sparked your curiosity, drop a ⭐ on a repo — or just say hi!</h3>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%"/>
</p>
