<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:0c4a6e,100:22d3ee&height=220&section=header&text=Shreyas%20Gowda%20S%20M&fontSize=52&fontColor=ffffff&fontAlignY=40&desc=AI%20Engineer%20%C2%B7%20Generative%20AI%20%C2%B7%20Computer%20Vision&descAlignY=62&descSize=17" width="100%" alt="Shreyas Gowda S M"/>

<a href="https://github.com/shreyasgowda23cse-crypto">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=1000&color=22D3EE&center=true&vCenter=true&width=760&height=40&lines=I+build+AI+systems+that+are+measured%2C+not+just+demoed.;RAG+pipelines+with+real+evaluation+harnesses.;Computer+vision+for+crowd+safety.;Open+to+AI%2FML+and+Software+Engineer+roles." alt="Typing intro"/>
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shreyas-gowda-s-m-04b18a395/)
[![Email](https://img.shields.io/badge/Email-Say%20hello-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:shreyasgowda.23cse@cambridge.edu.in)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto)
![Status](https://img.shields.io/badge/Status-Open%20to%20work-22d3ee?style=flat-square)
![Graduating](https://img.shields.io/badge/Graduating-2027-0c4a6e?style=flat-square)

</div>

<br/>

## Hello

I'm a final-year Computer Science student at **Cambridge Institute of Technology, Bengaluru**, building at the point where **language models meet real-world systems**.

I care about one thing more than most: **does it actually work, and can I prove it?** That is why my RAG projects ship with evaluation, and my vision projects ship with tracking and risk logic, not just detection boxes.

| | |
|---|---|
| **Focus** | Retrieval-Augmented Generation, LLM evaluation, computer vision |
| **Builds with** | Python, LangChain, FAISS, Ollama, YOLO, Flask, React |
| **Looking for** | AI/ML Engineer, GenAI Engineer, Software Engineer, graduate and internship roles |
| **Based in** | Bengaluru, India |

<br/>

## Featured Work

### PDF RAG Question Answering

> Ask a question, get an answer grounded in your document, then measure how faithful it was.

[![Repo](https://img.shields.io/badge/View%20repository-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto/PDF-RAG-Question-Answering)

```mermaid
flowchart LR
    A[PDF] --> B[Text extraction]
    B --> C[Chunking]
    C --> D[Embeddings]
    D --> E[(FAISS index)]
    Q[Question] --> F[Semantic retrieval]
    E --> F
    F --> G[Context + prompt]
    G --> H[Gemma 3 via Ollama]
    H --> I[Grounded answer]
    I --> J[Retrieval and faithfulness evaluation]
```

**Stack:** `Python` `LangChain` `FAISS` `Hugging Face` `Ollama` `Gemma 3`

- Runs the LLM **locally through Ollama**, so there is no API dependency and the documents stay private.
- Semantic retrieval over chunked, embedded document text.
- Answers are generated from retrieved context only, which reduces hallucination.
- Includes **retrieval and faithfulness evaluation**, so quality is measured rather than assumed.

<br/>

### CrowdVision AI

> From raw camera footage to a crowd risk signal.

[![Repo](https://img.shields.io/badge/View%20repository-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyasgowda23cse-crypto/CrowdVision-AI)

```mermaid
flowchart LR
    A[Video feed] --> B[YOLO detection]
    B --> C[DeepSORT tracking]
    C --> D[Movement and density features]
    D --> E[LSTM temporal model]
    E --> F[Risk estimate]
    F --> G[Flask API]
    G --> H[React dashboard]
```

**Stack:** `Python` `YOLO` `DeepSORT` `LSTM` `Flask` `React`

- Detects and counts people, then **tracks each individual across frames**.
- Analyses crowd movement and density over time, not just a single frame.
- Uses a sequence model to estimate **stampede risk** from spatiotemporal patterns.
- Full stack: a vision pipeline, a Flask backend, and a React frontend.

**Research:** IEEE-format paper, *"Stampede Risk Estimation Through Crowd Movement and Spatiotemporal Analysis"*, co-authored with my team.

<br/>

## Toolbox

<div align="center">

| Area | Technologies |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **GenAI and LLMs** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-0891B2?style=flat-square) ![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-2563EB?style=flat-square) |
| **Computer Vision** | ![YOLO](https://img.shields.io/badge/YOLO-00B4D8?style=flat-square) ![DeepSORT](https://img.shields.io/badge/DeepSORT-7C3AED?style=flat-square) ![LSTM](https://img.shields.io/badge/LSTM-0A9396?style=flat-square) |
| **Web** | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |

</div>

<br/>

## How I Work

| Principle | What it means in practice |
|:--|:--|
| **Measure first** | Every model gets an evaluation, not a vibe check. |
| **Ground the output** | Answers must trace back to retrieved evidence. |
| **Ship the full stack** | From model to API to interface, so it can be used. |
| **Stay honest** | I report what the system does, including where it fails. |

<br/>

## Currently Exploring

```text
> advanced RAG and retrieval optimisation
> LLM evaluation methods
> AI agents and agentic workflows
> production-grade Python engineering
> Linux and open-source contribution
```

<br/>

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=shreyasgowda23cse-crypto&show_icons=true&theme=tokyonight&hide_border=true&bg_color=00000000"/>
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=shreyasgowda23cse-crypto&show_icons=true&hide_border=true" alt="GitHub stats"/>
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=shreyasgowda23cse-crypto&layout=compact&theme=tokyonight&hide_border=true&bg_color=00000000"/>
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shreyasgowda23cse-crypto&layout=compact&hide_border=true" alt="Top languages"/>
</picture>

<br/>

<img width="70%" src="https://streak-stats.demolab.com?user=shreyasgowda23cse-crypto&theme=tokyonight&hide_border=true&background=00000000" alt="Contribution streak"/>

</div>

<br/>

## Let's Build Something

If you are working on retrieval, LLM evaluation, or vision systems, or hiring for graduate AI and software roles, I would like to talk.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's%20connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shreyas-gowda-s-m-04b18a395/)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreyasgowda.23cse@cambridge.edu.in)

<br/>

*Building today. Engineering tomorrow.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:0c4a6e,100:020617&height=110&section=footer" width="100%" alt=""/>

</div>
