<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:020617,45:0c4a6e,100:22d3ee&height=260&section=header&text=SHREYAS%20GOWDA%20S%20M&fontSize=54&fontColor=ffffff&fontAlignY=42&desc=I%20build%20AI%20systems%20you%20can%20measure%2C%20trust%20and%20ship.&descAlignY=64&descSize=18" width="100%" alt="Shreyas Gowda S M"/>

<a href="https://github.com/shreyasgowda23cse-crypto">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=22D3EE&center=true&vCenter=true&width=820&height=38&lines=Retrieval-Augmented+Generation+%7C+LLM+Evaluation;Computer+Vision+%7C+Multi-Object+Tracking+%7C+LSTM;Python+%C2%B7+LangChain+%C2%B7+FAISS+%C2%B7+YOLO+%C2%B7+React;Open+to+AI%2FML+and+Software+Engineer+roles+%7C+Class+of+2027" alt="Typing intro"/>
</a>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shreyas-gowda-s-m-04b18a395/)
[![Email](https://img.shields.io/badge/Email-Hire%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreyasgowda.23cse@cambridge.edu.in)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto)

<br/>

![Open to work](https://img.shields.io/badge/STATUS-OPEN%20TO%20WORK-22d3ee?style=flat-square&labelColor=020617)
![Graduating](https://img.shields.io/badge/GRADUATING-2027-22d3ee?style=flat-square&labelColor=020617)
![Location](https://img.shields.io/badge/BASE-BENGALURU%2C%20INDIA-22d3ee?style=flat-square&labelColor=020617)
![Research](https://img.shields.io/badge/IEEE--FORMAT%20PAPER-AUTHOR-22d3ee?style=flat-square&labelColor=020617)

</div>

<br/>

---

<br/>

## `whoami`

```python

class ShreyasGowda:
    role       = "AI / ML Engineer (final-year CSE, Cambridge Institute of Technology)"
    obsessions = ["retrieval quality", "LLM evaluation", "vision pipelines that track, not just detect"]
    stack      = ["Python", "LangChain", "FAISS", "Ollama", "YOLO", "DeepSORT", "LSTM", "Flask", "React"]
    philosophy = "If I cannot measure it, I do not ship it."
    looking_for = ["AI Engineer", "GenAI Engineer", "Software Engineer", "Graduate / Internship roles"]

    def build(self, idea):
        return self.prototype(idea).evaluate().iterate().ship()
```

<br/>

<table>
<tr>
<td width="25%" align="center"><h3>2</h3><sub>FLAGSHIP<br/>END-TO-END SYSTEMS</sub></td>
<td width="25%" align="center"><h3>1</h3><sub>IEEE-FORMAT<br/>RESEARCH PAPER</sub></td>
<td width="25%" align="center"><h3>100%</h3><sub>LOCAL LLM<br/>PRIVATE BY DESIGN</sub></td>
<td width="25%" align="center"><h3>Full stack</h3><sub>MODEL → API<br/>→ INTERFACE</sub></td>
</tr>
</table>

<br/>

---

<br/>

## Featured Systems

<table>
<tr>

<td width="50%" valign="top">

### PDF RAG Question Answering

*Grounded answers from your own documents, with quality that is measured.*

`Python` `LangChain` `FAISS` `Hugging Face` `Ollama` `Gemma 3`

- Ingests PDFs, chunks text, builds embeddings
- Semantic retrieval into a **context-grounded** prompt
- Runs **fully local** on Ollama, so documents never leave the machine
- Ships with **retrieval and faithfulness evaluation**

[![View repository](https://img.shields.io/badge/VIEW%20REPOSITORY-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto/PDF-RAG-Question-Answering)

</td>
<td width="50%" valign="top">

### CrowdVision AI

*From raw camera footage to a crowd-risk signal.*

`Python` `YOLO` `DeepSORT` `LSTM` `Flask` `React`

- Detects and counts people in video
- **Tracks each person across frames** to read movement
- Models density and motion over time with an LSTM
- Estimates **stampede risk** and serves it through a Flask API to a React dashboard

[![View repository](https://img.shields.io/badge/VIEW%20REPOSITORY-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto/CrowdVision-AI)

</td>

</tr>
</table>

<br/>

### Architecture: PDF RAG

```mermaid
flowchart LR
    A[PDF] --> B[Extract]
    B --> C[Chunk]
    C --> D[Embed]
    D --> E[(FAISS)]
    Q[Question] --> F[Retrieve top-k]
    E --> F
    F --> G[Grounded prompt]
    G --> H[Gemma 3 · Ollama]
    H --> I[Answer]
    I --> J{{Evaluate: retrieval + faithfulness}}
```

### Architecture: CrowdVision AI

```mermaid
flowchart LR
    A[Video] --> B[YOLO<br/>detect]
    B --> C[DeepSORT<br/>track]
    C --> D[Density and<br/>movement features]
    D --> E[LSTM<br/>temporal model]
    E --> F[Risk score]
    F --> G[Flask API]
    G --> H[React dashboard]

```

<!--
OPTIONAL: uncomment and fill with YOUR real measured numbers only.

| System | Metric | Result |
|:--|:--|:--|
| PDF RAG | Retrieval hit-rate @ k | __ |
| PDF RAG | Faithfulness score | __ |
| CrowdVision AI | Counting accuracy | __ |
| CrowdVision AI | Tracking quality (e.g. ID switches) | __ |
-->

<br/>

---

<br/>

## Research

<table>
<tr>
<td>

**Stampede Risk Estimation Through Crowd Movement and Spatiotemporal Analysis**
*IEEE-format paper, co-authored with my project team.*

Estimating stampede risk from **how a crowd moves over time**, not from a headcount alone. This is the research foundation behind CrowdVision AI.

</td>
</tr>

</table>

<br/>

---

<br/>

## Engineering Decisions

<details>
<summary><b>Why run the LLM locally?</b></summary>
<br/>
Private documents should not have to leave the machine. Running Gemma 3 through Ollama removes API cost and data-exposure risk, and it makes the system reproducible for anyone who clones the repo.
</details>

<details>
<summary><b>Why evaluate retrieval and faithfulness separately?</b></summary>
<br/>
A wrong answer can come from bad retrieval or from a model ignoring good context. Measuring both tells you which half to fix instead of guessing.
</details>

<details>
<summary><b>Why track people instead of only counting them?</b></summary>
<br/>
A count says how many people are present. Tracking says where each person is going, and risk lives in movement: surges, opposing flows, and sudden changes in speed.
</details>

<details>
<summary><b>Why a sequence model for risk?</b></summary>
<br/>
Danger develops over seconds, not in a single frame. An LSTM reads the trend, so the estimate reflects how the situation is evolving.

</details>

<br/>

---

<br/>

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,js,react,flask,git,github,linux,vscode&theme=dark" alt="Core stack"/>

<br/><br/>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-0891B2?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-2563EB?style=flat-square)
![YOLO](https://img.shields.io/badge/YOLO-00B4D8?style=flat-square)
![DeepSORT](https://img.shields.io/badge/DeepSORT-7C3AED?style=flat-square)
![LSTM](https://img.shields.io/badge/LSTM-0A9396?style=flat-square)

</div>

<br/>

---


<br/>

## Now Exploring

| Track | Focus |
|:--|:--|
| **Retrieval** | Advanced RAG and retrieval optimisation |
| **Evaluation** | Systematic LLM evaluation methods |
| **Agents** | AI agents and agentic workflows |
| **Engineering** | Production-grade Python, Linux, open source |

<br/>

---

<br/>

<div align="center">

## Let's build something that works

*If you are hiring for AI, GenAI or software roles, or working on retrieval and vision, I would like to hear from you.*

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's%20connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shreyas-gowda-s-m-04b18a395/)
[![Email](https://img.shields.io/badge/Email-shreyasgowda.23cse@cambridge.edu.in-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreyasgowda.23cse@cambridge.edu.in)

<br/>

*Building today. Engineering tomorrow.*


<img src="https://capsule-render.vercel.app/api?type=venom&color=0:22d3ee,50:0c4a6e,100:020617&height=110&section=footer" width="100%" alt=""/>

</div>
