<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,30:0c1a35,60:0c4a6e,85:0891b2,100:22d3ee&height=280&section=header&text=Shreyas%20Gowda%20S%20M&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Engineering%20intelligent%20systems%2C%20end%20to%20end.&descSize=17&descAlignY=60&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=1000&color=22D3EE&center=true&vCenter=true&width=820&height=45&lines=Generative+AI.+Computer+Vision.+Backend+Systems.;From+raw+video+to+risk+signals.;From+documents+to+grounded+answers.;Building+things%2C+breaking+things%2C+understanding+why+they+work." alt="tagline"/>

<br/><br/>

<img src="https://img.shields.io/badge/OPEN_TO_WORK-AI_%C2%B7_GenAI_%C2%B7_Backend-22C55E?style=for-the-badge&labelColor=020617"/>
<img src="https://img.shields.io/badge/CLASS_OF-2027-0891B2?style=for-the-badge&labelColor=020617"/>
<img src="https://img.shields.io/badge/BENGALURU-INDIA-0E7490?style=for-the-badge&labelColor=020617"/>

<br/><br/>

<a href="https://linkedin.com/in/shreyas-gowda-s-m-04b18a395"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/shreyasgowda23cse-crypto?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

<br/><br/>

**[About](#about) · [Stack](#stack) · [Selected Work](#selected-work) · [Explorations](#explorations) · [Principles](#principles) · [Now](#now)**

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:020617,50:0c4a6e,100:22d3ee&height=2&section=header" width="100%"/>

## About

I'm a Computer Science Engineering student at **Cambridge Institute of Technology, Bengaluru** (class of 2027). My work sits where **Generative AI, Computer Vision and Backend Systems** meet.

I care less about which model is fashionable and more about what makes a system actually work: how information is retrieved, how components talk to each other, where it breaks, and why.

What I like building:


- Systems that turn camera footage into usable safety signals.
- Retrieval pipelines that make LLM answers grounded instead of confident guesses.
- Complete applications: model, API and interface, connected and running.

I'm looking for internship and full-time roles in **AI engineering and backend development**, on a team that ships.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0c1a35','primaryBorderColor':'#22d3ee','primaryTextColor':'#e6fbff','lineColor':'#22d3ee'}}}%%
flowchart LR
    A["Understand the problem"] --> B["Break it down"]
    B --> C["Prototype"]
    C --> D["Measure"]
    D -->|weak| B
    D -->|solid| E["Integrate and ship"]
    E --> F["Iterate"]
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:020617,50:0c4a6e,100:22d3ee&height=2&section=header" width="100%"/>

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,js,react,flask,opencv,git,github,vscode&theme=dark&perline=8"/>

</div>

<br/>

| Area | Technologies |
|:--|:--|

| **Generative AI** | LLMs · Prompt Engineering · Embeddings · OpenAI API |
| **Retrieval** | RAG · Vector Search · BM25 · Hybrid Retrieval · Cross-Encoder Reranking |
| **Computer Vision** | YOLO · OpenCV · DeepSORT · Multi-Object Tracking |
| **Machine Learning** | Deep Learning · LSTM · Model Evaluation |
| **Backend** | Python · Flask · REST APIs |
| **Frontend** | React · JavaScript |
| **Tooling** | Git · GitHub · VS Code · LangChain |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:020617,50:0c4a6e,100:22d3ee&height=2&section=header" width="100%"/>

## Selected Work

### CrowdVision AI
**Crowd monitoring and stampede risk estimation**

> What if a camera could do more than record an incident, and help catch the warning signs before one?

| | |
|:--|:--|
| **Problem** | Crowd incidents are usually noticed too late. |
| **Approach** | Detect and track people, estimate density, analyse movement, and surface risk. |
| **Output** | A Flask API feeding a React dashboard. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0c1a35','primaryBorderColor':'#22d3ee','primaryTextColor':'#e6fbff','lineColor':'#22d3ee'}}}%%
flowchart LR
    A["Video Input"] --> B["YOLO Detection"]
    B --> C["DeepSORT Tracking"]
    C --> D["Crowd Density"]
    C --> E["LSTM Movement Analysis"]
    D --> F["Risk Estimation"]
    E --> F

    F --> G["Flask API"]
    G --> H["React Dashboard"]
```

<!-- ADD HERE: a screenshot or demo GIF of the dashboard. Example: <img src="docs/demo.gif" width="100%"/> -->
<!-- ADD HERE: one real metric, e.g. "Runs at X FPS on Y hardware" or "Tracked N people across M frames". Only add numbers you measured. -->

**Stack:** `Python` `OpenCV` `YOLO` `DeepSORT` `LSTM` `Flask` `React`

<a href="https://github.com/shreyasgowda23cse-crypto/CrowdVision-AI"><img src="https://img.shields.io/badge/View_Repository-DC2626?style=for-the-badge&logo=github&logoColor=white"/></a>

<br/>

### RAG Evaluation Harness
**Measuring what actually makes retrieval better**

> The point isn't connecting a PDF to an LLM. It's knowing which retrieval strategy is better, and proving it.

| | |
|:--|:--|
| **Problem** | LLMs answer confidently even when the retrieved context is weak. |
| **Approach** | Compare chunking, BM25, semantic, hybrid and reranked retrieval side by side. |
| **Output** | A harness that evaluates retrieval quality and the final LLM response. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0c1a35','primaryBorderColor':'#22d3ee','primaryTextColor':'#e6fbff','lineColor':'#22d3ee'}}}%%
flowchart TD
    A["PDF Documents"] --> B["Chunking"]
    B --> C["Embeddings"]
    C --> D[("Vector Database")]
    B --> E["BM25 Index"]
    D --> F["Hybrid Retrieval"]

    E --> F
    F --> G["Cross-Encoder Reranking"]
    G --> H["LLM Generation"]
    H --> I["Evaluation"]
```

<!-- ADD HERE: a small results table comparing strategies (BM25 vs semantic vs hybrid vs reranked) with your real scores. -->

**Stack:** `Python` `LangChain` `OpenAI API` `Embeddings` `Vector DB` `BM25` `Cross-Encoders`

<!-- ADD HERE: repo link button, same format as CrowdVision -->

<br/>

### Python GenAI Tutor
**Learning AI by building an AI tutor**

A small interactive Python application that uses an LLM to explain technical topics in beginner-friendly language, with structured prompts for consistent output.

**Stack:** `Python` `OpenAI API` `Prompt Engineering`

<br/>

### Fake News Detector
**Exploring automated news credibility assessment**

A web application that approaches online information with a critical eye.

**Stack:** `JavaScript`

<a href="https://github.com/shreyasgowda23cse-crypto/Fake-news-detector"><img src="https://img.shields.io/badge/View_Repository-16A34A?style=for-the-badge&logo=github&logoColor=white"/></a>


<img src="https://capsule-render.vercel.app/api?type=rect&color=0:020617,50:0c4a6e,100:22d3ee&height=2&section=header" width="100%"/>

## Explorations

Ideas I've taken through hackathons and ideathons.

| Project | Direction |
|:--|:--|
| **IRIS** | Infrared image colorization, built for the ISRO Bharatiya Antariksh Hackathon |
| **KAVACH AI** | Safety-aware route recommendation |
| **BhoomiFind AI** | AI-powered land discovery |
| **FitTwin** | Digital twin for fit and try-on in e-commerce |
| **AssetBrain** | Industrial AI platform concept |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:020617,50:0c4a6e,100:22d3ee&height=2&section=header" width="100%"/>

## Principles

```text
01  Understand the problem before choosing the technology.
02  If it can't be measured, it can't be improved.
03  A system only counts when the model, the API and the interface all run.
04  Understand why it works, not just that it runs.
05  Every failure is information. Debug it properly.
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:020617,50:0c4a6e,100:22d3ee&height=2&section=header" width="100%"/>

## Now

- Building more reliable RAG architectures and retrieval evaluation.
- Real-time computer vision and detection systems.

- Python backend and system design fundamentals.
- Taking projects from prototype to deployed application.

<div align="center">

<br/>

*Outside the code: tennis, technology, good movies, and learning something I didn't know yesterday.*

<br/>

> **"The best way to understand something is to build it."**

<br/>

### Have an interesting problem? Let's talk.

<a href="https://linkedin.com/in/shreyas-gowda-s-m-04b18a395"><img src="https://img.shields.io/badge/LinkedIn-Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/shreyasgowda23cse-crypto"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,40:0c4a6e,70:0c1a35,100:020617&height=110&section=footer" width="100%"/>

</div>
