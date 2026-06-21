# Siddharth Singh

 ## Hi there 👋
Backend engineer focused on distributed systems and high-throughput infrastructure. I build things that run at scale — matching engines, real-time support platforms, event-driven pipelines. Currently finishing BTech CS at IIIT Sonepat (2026) and actively looking for backend/SWE roles.
 
---
 
## What I've Built
 
### [NexusBench](https://github.com/sidsingh04/NexusBench) — HFT Matching Engine Benchmarking Platform
A Kubernetes-orchestrated platform that sandboxes untrusted CLOB matching engines and stress-tests them at **50K+ orders/sec** across three volatility regimes — co-evaluating correctness and sub-millisecond P99 latency simultaneously. Correctness acts as a score multiplier so broken engines can't hide behind raw throughput.
 
`Go` `Kubernetes` `Redpanda` `KEDA` `Terraform` `TimescaleDB` `GKE`
 
Key decisions worth reading about: RFC 6455 WebSocket transport from stdlib only · KEDA autoscaling on consumer-group lag · atomic file rename for cross-process write safety · 20-scenario deterministic pre-flight gate that rejects broken engines before they consume a benchmark slot.
 
### [CogniFlow](https://github.com/sidsingh04/CogniFlow) — Real-Time SaaS Support Platform *(Built @ Restroworks)*
A support platform with WebSocket-based agent–supervisor sync, AWS EventBridge SLA alerting, and a cost-staged hybrid retrieval pipeline: Atlas Search → Jaccard tag filtering → Gemini embedding re-ranking — backed by a self-healing tag normaliser that writes fuzzy/vector hits back as aliases, continuously improving KB relevance without manual curation.
 
`Node.js` `TypeScript` `MongoDB` `React` `AWS (S3, SQS, EventBridge)`
 
Impact: **30% reduction in API latency** · **40% improvement in KB relevance** · **3 min faster** agent search-to-resolution.
 
---
 
## Experience
 
| | Role | Period |
|---|---|---|
| **Restroworks** | SDE Intern | Jan 2026 – Mar 2026 |
| **IDEMIA Syscom India** | Technical Intern | Jun 2025 – Aug 2025 |
| **Amazon** | ML Summer School 2025 — selected top 3% of 80,000+ applicants | Aug 2025 |
 
---
 
## Stack
 
**Languages**
 
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
 
**Infrastructure & Backend**
 
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
 
**Databases**
 
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black)
 
---
 
## Stats
 
<p align="left">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=sidsingh04&show_icons=true&hide_border=true&count_private=true&hide=prs&theme=default" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sidsingh04&layout=compact&hide_border=true&theme=default&langs_count=6" />
</p>
700+ problems solved on LeetCode.
 
---
 
## Reach Me
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sidsingh04-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/sidsingh04)
[![Email](https://img.shields.io/badge/Email-singhsiddharth1208@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:singhsiddharth1208@gmail.com)
