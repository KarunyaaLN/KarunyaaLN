<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="LN Karunyaa. I build AI systems, then check their work." width="100%">
</picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Lora&amp;weight=500&amp;size=22&amp;pause=1400&amp;color=F58DB2&amp;vCenter=true&amp;width=620&amp;height=40&amp;lines=Fact-checking+LLMs%2C+one+claim+at+a+time;AWS+Certified+Solutions+Architect;RAG%2C+NLP+and+serverless+systems;Computer+Science+at+VIT+Chennai">
  <img src="https://readme-typing-svg.demolab.com?font=Lora&amp;weight=500&amp;size=22&amp;pause=1400&amp;color=B3245C&amp;vCenter=true&amp;width=620&amp;height=40&amp;lines=Fact-checking+LLMs%2C+one+claim+at+a+time;AWS+Certified+Solutions+Architect;RAG%2C+NLP+and+serverless+systems;Computer+Science+at+VIT+Chennai" alt="Fact-checking LLMs, one claim at a time">
</picture>

I'm a final-year Computer Science student at VIT Chennai. I work on LLM and retrieval systems, and on the AWS and backend plumbing that keeps them running. The part I care about most is what happens after a model answers: is it true, and how would you know?

<p>
<a href="mailto:lnkarunyaa@gmail.com"><img src="https://img.shields.io/badge/Email-B3245C?style=for-the-badge&amp;logo=gmail&amp;logoColor=F6B3CB" alt="Email"></a>
<a href="https://linkedin.com/in/karunyaa-ln"><img src="https://img.shields.io/badge/LinkedIn-143D30?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://github.com/KarunyaaLN"><img src="https://img.shields.io/badge/GitHub-2F6B57?style=for-the-badge&amp;logo=github&amp;logoColor=F6B3CB" alt="GitHub"></a>
</p>

## At a glance

<table>
<tr><td><b>Studying</b></td><td>B.Tech Computer Science, VIT Chennai (CGPA 8.93, class of 2027)</td></tr>
<tr><td><b>Focus</b></td><td>LLM verification, retrieval, NLP, serverless AWS</td></tr>
<tr><td><b>Latest role</b></td><td>AI Pipeline Intern, Maaya Analytics</td></tr>
<tr><td><b>Certified</b></td><td>AWS Solutions Architect – Associate, AWS AI Practitioner</td></tr>
</table>

## [TrustGuard](https://github.com/KarunyaaLN/TrustGuard)

**A fact-checker for medical answers written by LLMs.** It runs offline-first, breaks each answer into individual claims, and checks every one against sources such as WHO, CDC, openFDA, MedlinePlus and PubMed.

`python` `ollama` `faiss` `deberta-v3` `rag`

```mermaid
flowchart LR
    A["Local LLM<br/>answers"] --> B["Split into<br/>claims"]
    B --> C["Retrieve<br/>evidence"]
    C --> D{"Judge and<br/>score"}
    D -->|"75 or above"| E["Trusted"]
    D -->|"below 75, or<br/>safety flag"| F["Repair or<br/>human review"]
```

When something fails, only the flagged claims are rewritten. The verified ones stay exactly as they were.

| In a 30-answer pilot | Result |
| :-- | :-- |
| Swapped citations caught | **80%** (Wilcoxon p = 0.0098) |
| Changed facts caught | **85%** |
| Known weak spot | Negation. It still struggles to spot a claim that has been flipped to its opposite. |

<details>
<summary><b>How it works underneath</b></summary>
<br>

- **Generation:** Qwen3-1.7B through Ollama writes the answer and extracts atomic claims.
- **Retrieval:** TF-IDF and MiniLM dense search (FAISS), combined with reciprocal rank fusion.
- **Judging:** a DeBERTa-v3 NLI model compares each claim with the retrieved evidence.
- **Scoring:** evidence support, source reliability, answer stability and citation quality.
- **Repair:** evidence-guided rewriting, capped at two attempts.

</details>

## [SereniTy](https://github.com/KarunyaaLN/SereniTy1)

**A mental wellness platform** with an anonymous Story Wall, a Petition Board and a private Gratitude Journal.

I built it full-stack, then moved it to serverless AWS: S3 and CloudFront for hosting, API Gateway and Lambda for the API, DynamoDB for data and Cognito for sign-in. IAM, CloudWatch, CloudTrail, SNS and AWS Config cover access, monitoring and auditing.

`lambda` `api gateway` `dynamodb` `cognito` `cloudfront`

## Where I've worked

**Maaya Analytics (ChangeBegins AI)**, AI Pipeline Intern, May to Jul 2026<br>
Built a pipeline that writes aptitude questions, then independently verifies and corrects them. The verifier reached 90.4% accuracy and 92.6% recall, and 85% of 500 questions passed QC. Embedding search catches duplicates even when the wording changes.<br>
<sub>n8n, Anthropic API, Supabase, Celery, Redis, Power BI</sub>

**Ikomet Technology Solutions**, AI/ML Development Intern, Jun to Jul 2025<br>
Built [IntelliForms](https://github.com/KarunyaaLN/Intelliforms), an assistant that fills, validates and summarises enterprise forms. It reads scanned bills and handwritten notes, takes speech input, and recommends whether to approve or reject.<br>
<sub>OCR, Random Forest, anomaly detection</sub>

**VIT Chennai**, Summer Research Intern, May to Jul 2025<br>
Fine-tuned Qwen2.5-VL to read students' hand-drawn diagrams and describe them, using course material to make sense of the messy ones.

## What I reach for

| For | I use |
| :-- | :-- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-143D30?style=flat-square&logo=python&logoColor=F6B3CB) ![Java](https://img.shields.io/badge/Java-143D30?style=flat-square&logo=openjdk&logoColor=F6B3CB) ![C](https://img.shields.io/badge/C-143D30?style=flat-square&logo=c&logoColor=F6B3CB) ![C++](https://img.shields.io/badge/C%2B%2B-143D30?style=flat-square&logo=cplusplus&logoColor=F6B3CB) ![JavaScript](https://img.shields.io/badge/JavaScript-143D30?style=flat-square&logo=javascript&logoColor=F6B3CB) ![SQL](https://img.shields.io/badge/SQL-143D30?style=flat-square) |
| **Models** | ![PyTorch](https://img.shields.io/badge/PyTorch-143D30?style=flat-square&logo=pytorch&logoColor=F6B3CB) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-143D30?style=flat-square&logo=huggingface&logoColor=F6B3CB) ![scikit-learn](https://img.shields.io/badge/scikit--learn-143D30?style=flat-square&logo=scikitlearn&logoColor=F6B3CB) |
| **LLMs and retrieval** | ![Anthropic API](https://img.shields.io/badge/Anthropic%20API-143D30?style=flat-square&logo=anthropic&logoColor=F6B3CB) ![Ollama](https://img.shields.io/badge/Ollama-143D30?style=flat-square&logo=ollama&logoColor=F6B3CB) ![FAISS](https://img.shields.io/badge/FAISS-143D30?style=flat-square) ![n8n](https://img.shields.io/badge/n8n-143D30?style=flat-square&logo=n8n&logoColor=F6B3CB) |
| **Backend and data** | ![Celery](https://img.shields.io/badge/Celery-143D30?style=flat-square&logo=celery&logoColor=F6B3CB) ![Redis](https://img.shields.io/badge/Redis-143D30?style=flat-square&logo=redis&logoColor=F6B3CB) ![Supabase](https://img.shields.io/badge/Supabase-143D30?style=flat-square&logo=supabase&logoColor=F6B3CB) ![MongoDB](https://img.shields.io/badge/MongoDB-143D30?style=flat-square&logo=mongodb&logoColor=F6B3CB) ![Firebase](https://img.shields.io/badge/Firebase-143D30?style=flat-square&logo=firebase&logoColor=F6B3CB) ![Power BI](https://img.shields.io/badge/Power%20BI-143D30?style=flat-square) |
| **AWS** | ![Lambda](https://img.shields.io/badge/Lambda-143D30?style=flat-square) ![API Gateway](https://img.shields.io/badge/API%20Gateway-143D30?style=flat-square) ![DynamoDB](https://img.shields.io/badge/DynamoDB-143D30?style=flat-square) ![S3](https://img.shields.io/badge/S3-143D30?style=flat-square) ![CloudFront](https://img.shields.io/badge/CloudFront-143D30?style=flat-square) ![Cognito](https://img.shields.io/badge/Cognito-143D30?style=flat-square) ![IAM](https://img.shields.io/badge/IAM-143D30?style=flat-square) |
| **Web and tools** | ![React](https://img.shields.io/badge/React-143D30?style=flat-square&logo=react&logoColor=F6B3CB) ![HTML](https://img.shields.io/badge/HTML-143D30?style=flat-square&logo=html5&logoColor=F6B3CB) ![CSS](https://img.shields.io/badge/CSS-143D30?style=flat-square&logo=css&logoColor=F6B3CB) ![Git](https://img.shields.io/badge/Git-143D30?style=flat-square&logo=git&logoColor=F6B3CB) |

## Verified elsewhere

- [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/5e48b467-1f9e-4bb0-b19e-c6daf03031c3), November 2025
- [AWS Certified AI Practitioner](https://www.credly.com/badges/86f5a790-c555-454c-aa4e-1addf9541662), November 2026

## Away from the pipeline

I teach Scratch to school students with VITeach, and coordinate hackathons and startup events with Vertex.

## On GitHub

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=KarunyaaLN&amp;show_icons=true&amp;hide_rank=true&amp;icon_color=F58DB2&amp;ring_color=F58DB2&amp;hide_border=true&amp;bg_color=12302A&amp;title_color=F58DB2&amp;text_color=E4F0E9">
  <img src="https://github-readme-stats.vercel.app/api?username=KarunyaaLN&amp;show_icons=true&amp;hide_rank=true&amp;icon_color=B3245C&amp;ring_color=B3245C&amp;hide_border=true&amp;bg_color=E6F0EA&amp;title_color=143D30&amp;text_color=143D30" alt="Karunyaa's GitHub stats" height="170">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=KarunyaaLN&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;bg_color=12302A&amp;title_color=F58DB2&amp;text_color=E4F0E9">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=KarunyaaLN&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;bg_color=E6F0EA&amp;title_color=143D30&amp;text_color=143D30" alt="Most used languages" height="170">
</picture>
</p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" alt="Every claim deserves a second look." width="100%">
</picture>
</p>
