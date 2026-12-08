<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:0c4a6e,100:22d3ee&height=150&section=header" width="100%" alt=""/>

<h1>SHREYAS GOWDA S M</h1>

<h3>AI / ML Engineer · Generative AI · Computer Vision</h3>

<a href="https://github.com/shreyasgowda23cse-crypto">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=22D3EE&center=true&vCenter=true&width=820&height=38&lines=I+build+AI+systems+you+can+measure%2C+trust+and+ship.;RAG+%7C+LLM+Evaluation+%7C+Computer+Vision+%7C+Compilers;Open+to+AI%2FML+and+Software+Engineer+roles+%7C+Class+of+2027" alt="Typing intro"/>
</a>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shreyas-gowda-s-m-04b18a395/)
[![Email](https://img.shields.io/badge/Email-Hire%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreyasgowda.23cse@cambridge.edu.in)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto)

![Status](https://img.shields.io/badge/STATUS-OPEN%20TO%20WORK-22d3ee?style=flat-square&labelColor=020617)
![Graduating](https://img.shields.io/badge/GRADUATING-2027-22d3ee?style=flat-square&labelColor=020617)
![Base](https://img.shields.io/badge/BASE-BENGALURU%2C%20INDIA-22d3ee?style=flat-square&labelColor=020617)

</div>

<br/>

---

## `Know Me`

```python
from dataclasses import dataclass, field


class MeasurementError(Exception):
    """Raised when something tries to ship without evidence."""


@dataclass(frozen=True)
class Engineer:
    name: str = "Shreyas Gowda S M"
    base: str = "Bengaluru, India"
    education: str = "B.E. Computer Science, Cambridge Institute of Technology (2027)"
    domains: tuple = ("Generative AI", "Computer Vision", "Systems")
    stack: tuple = ("Python", "LangChain", "FAISS", "Ollama", "YOLO",
                    "DeepSORT", "LSTM", "Flask", "React")
    open_to: tuple = ("AI Engineer", "GenAI Engineer", "Software Engineer",
                      "Graduate / Internship roles")

    def ship(self, system):
        """Philosophy, enforced in code: no measurement, no release."""
        if not system.evaluated:
            raise MeasurementError(f"{system.name}: not measured, not shipped.")
        return system


me = Engineer()
```

```text
shreyas@bengaluru:~$ cat profile.txt

  NAME        Shreyas Gowda S M
  FOCUS       RAG · LLM evaluation · computer vision · compilers
  SHIPPED     4 end-to-end projects, 1 IEEE-format research paper
  LLM         runs locally via Ollama, private by design
  RANGE       model -> API -> interface
  RULE        if I cannot measure it, I do not ship it
  STATUS      open to work, class of 2027

shreyas@bengaluru:~$ _
```

<br/>

<div align="center">

![Projects](https://img.shields.io/badge/PROJECTS-4%20END--TO--END-22d3ee?style=for-the-badge&labelColor=020617)
![Research](https://img.shields.io/badge/RESEARCH-1%20IEEE--FORMAT%20PAPER-22d3ee?style=for-the-badge&labelColor=020617)
![LLM](https://img.shields.io/badge/LLM-LOCAL%20%C2%B7%20PRIVATE-22d3ee?style=for-the-badge&labelColor=020617)
![Range](https://img.shields.io/badge/RANGE-MODEL%20%E2%86%92%20API%20%E2%86%92%20UI-22d3ee?style=for-the-badge&labelColor=020617)

</div>

<br/>

### Capability Map

Every skill below is tied to something I actually built.

| Capability | What I did with it | Proof |
|:--|:--|:--|
| **Retrieval (RAG)** | Chunking, embeddings, semantic search, grounded generation | PDF RAG Question Answering |
| **LLM evaluation** | Separate retrieval and faithfulness measurement | PDF RAG Question Answering |
| **Local LLM serving** | Gemma 3 on Ollama, no external API | PDF RAG Question Answering |
| **Detection and tracking** | YOLO detection with DeepSORT identity tracking | CrowdVision AI |
| **Sequence modelling** | LSTM over movement and density for risk estimation | CrowdVision AI, IEEE-format paper |
| **Real-time vision** | Multi-camera anomaly detection | Multi-Camera Anomaly Detection |
| **Systems and compilers** | Compilation stages and optimization passes | Mini Compiler |
| **Full-stack delivery** | Flask backend with React dashboard | CrowdVision AI |

<br/>

### How I Build

```mermaid
flowchart LR
    A([Idea]) --> B[Prototype]
    B --> C{Measure}
    C -- fails --> D[Diagnose<br/>retrieval or model?]
    D --> B
    C -- passes --> E[Harden<br/>API + interface]
    E --> F([Ship])


---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### 01 · PDF RAG Question Answering
*Grounded answers from your own documents, with measured quality.*

`Python` `LangChain` `FAISS` `Hugging Face` `Ollama` `Gemma 3`

- Ingests PDFs, chunks, embeds, retrieves semantically
- Context-grounded generation on a **fully local** LLM
- Ships with **retrieval and faithfulness evaluation**

[![Repo](https://img.shields.io/badge/VIEW%20REPOSITORY-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto/PDF-RAG-Question-Answering)

</td>
<td width="50%" valign="top">

### 02 · CrowdVision AI
*From raw camera footage to a crowd-risk signal.*

`Python` `YOLO` `DeepSORT` `LSTM` `Flask` `React`

- Detects, counts and **tracks people across frames**
- Models density and movement over time with an LSTM
- Estimates **stampede risk**, served by Flask to a React dashboard

[![Repo](https://img.shields.io/badge/VIEW%20REPOSITORY-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto/CrowdVision-AI)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 · Mini Compiler with Optimization Passes
*A compiler built from scratch, with real optimization stages.*

<!-- ADD: tech stack, e.g. `Python` `C` ... -->

- Compiles source code through multiple stages
- Applies **optimization passes** to improve generated output
<!-- ADD: 1-2 specific bullets, e.g. which passes you implemented -->

[![Repo](https://img.shields.io/badge/VIEW%20REPOSITORY-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto)

</td>
<td width="50%" valign="top">

### 04 · Multi-Camera Real-Time Anomaly Detection
*Spotting unusual events across several live camera feeds.*

<!-- ADD: tech stack -->

- Processes **multiple camera streams in real time**
- Detects anomalous activity automatically
<!-- ADD: 1-2 specific bullets, e.g. model used, latency, what counts as an anomaly -->

[![Repo](https://img.shields.io/badge/VIEW%20REPOSITORY-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto)

</td>
</tr>
</table>

### Architecture: PDF RAG

```mermaid
flowchart LR
    A[PDF] --> B[Extract] --> C[Chunk] --> D[Embed] --> E[(FAISS)]
    Q[Question] --> F[Retrieve top-k]
    E --> F --> G[Grounded prompt] --> H[Gemma 3 · Ollama] --> I[Answer]
    I --> J{{Evaluate: retrieval + faithfulness}}
```

### Architecture: CrowdVision AI

```mermaid
flowchart LR
    A[Video] --> B[YOLO detect] --> C[DeepSORT track] --> D[Density + movement] --> E[LSTM] --> F[Risk score] --> G[Flask API] --> H[React dashboard]
```

---

## Research

**Stampede Risk Estimation Through Crowd Movement and Spatiotemporal Analysis**
*IEEE-format paper, co-authored with my project team.* Estimating stampede risk from how a crowd moves over time, not from a headcount alone.

---

## Engineering Decisions

<details>
<summary><b>Why run the LLM locally?</b></summary>
<br/>Private documents should not have to leave the machine. Ollama removes API cost and data-exposure risk, and anyone can reproduce the system.
</details>

<details>
<summary><b>Why evaluate retrieval and faithfulness separately?</b></summary>
<br/>A wrong answer can come from bad retrieval or from a model ignoring good context. Measuring both shows which half to fix.
</details>

<details>
<summary><b>Why track people instead of only counting them?</b></summary>
<br/>A count says how many people are there. Tracking says where they are going, and crowd risk lives in movement.
</details>

---

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,js,react,flask,git,github,linux,vscode&theme=dark" alt="Core stack"/>

<br/><br/>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-0891B2?style=flat-square)
![YOLO](https://img.shields.io/badge/YOLO-00B4D8?style=flat-square)
![DeepSORT](https://img.shields.io/badge/DeepSORT-7C3AED?style=flat-square)
![LSTM](https://img.shields.io/badge/LSTM-0A9396?style=flat-square)

</div>

---

## Now Exploring

| Track | Focus |
|:--|:--|
| **Retrieval** | Advanced RAG and retrieval optimisation |
| **Evaluation** | Systematic LLM evaluation methods |
| **Agents** | AI agents and agentic workflows |
| **Engineering** | Production-grade Python, Linux, open source |

---

<div align="center">

## Let's build something that works

*Hiring for AI, GenAI or software roles? I would like to hear from you.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's%20connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shreyas-gowda-s-m-04b18a395/)
[![Email](https://img.shields.io/badge/Email-shreyasgowda.23cse@cambridge.edu.in-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreyasgowda.23cse@cambridge.edu.in)

<br/>

*Building today. Engineering tomorrow.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:0c4a6e,100:020617&height=110&section=footer" width="100%" alt=""/>

</div>
