<div align="center">

<img width="100%" alt="Daniel Khozaie: AI engineer, ML researcher, quant developer and founder" src="assets/hero.svg"/>

</div>

<!-- Contacts: add links, then move out of the comment
<p align="center"><a href="LINKEDIN_URL">LinkedIn</a> · <a href="mailto:YOU@EXAMPLE.COM">Email</a> · <a href="CV_URL">CV</a></p>
-->

## 🪪 Model Card

```yaml
model: daniel-khozaie
tasks: [llm-inference, post-training, rag, agents, quant-research]
languages: [go, python, typescript, c++]
pipeline: research -> engineer -> optimize -> scale
deployed_in: [zingup, ezztrip, votz, abrso]
```

## 🧬 Architecture

```mermaid
flowchart LR
    R["🔬 Research<br/>LLMs · training · evaluation"] --> E["⚙️ Engineering<br/>distributed systems · data"]
    E --> O["⚡ Optimization<br/>KV cache · quantization"]
    O --> P["🚀 Products<br/>Zingup · EzzTrip · Votz · Abrso"]
    Q["📈 Quant Finance<br/>time series · risk"] --> E
    P -. feedback .-> R
```

## 🏁 Checkpoints

| # | Project | Area |
|:-:|---|:-:|
| `01` | **[moe-routing-drift-bench](https://github.com/THEDANIIEL/moe-routing-drift-bench)**<br/>How quantization changes expert routing in MoE models | `quantization` |
| `02` | **[industrial-rag-qa](https://github.com/THEDANIIEL/industrial-rag-qa)**<br/>Refused all 8 unanswerable eval questions; 2 false refusals out of 12 answerable | `rag` |
| `03` | **[ory-ui-console](https://github.com/THEDANIIEL/ory-ui-console)**<br/>Admin dashboard for Ory Kratos, Hydra and Keto | `product` |
| `04` | **[livelora](https://github.com/THEDANIIEL/livelora)**<br/>KV-cache migration across LoRA updates, from the paper | `inference` |
| `05` | **[cross-model-kv-transfer](https://github.com/THEDANIIEL/cross-model-kv-transfer)**<br/>Closed-form KV-cache transfer within a model family | `inference` |
| `06` | **[grpo-hallucination-audit](https://github.com/THEDANIIEL/grpo-hallucination-audit)**<br/>GRPO variants and a hallucination audit | `post-training` |

## 🧰 Dependencies

<div align="center">

<h3>Languages</h3>

<img alt="Go, Python, TypeScript, C++, JavaScript, Bash" src="https://skillicons.dev/icons?i=go,python,ts,cpp,js,bash&theme=dark"/>

<h3>AI / ML</h3>

<img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
<img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-B8860B?style=for-the-badge&logo=huggingface&logoColor=white"/>
<img alt="vLLM" src="https://img.shields.io/badge/vLLM-6D28D9?style=for-the-badge"/>
<img alt="Ollama" src="https://img.shields.io/badge/Ollama-111827?style=for-the-badge&logo=ollama&logoColor=white"/>
<img alt="Transformers" src="https://img.shields.io/badge/Transformers-2563EB?style=for-the-badge"/>
<img alt="Fine-tuning" src="https://img.shields.io/badge/Fine--tuning-7C3AED?style=for-the-badge"/>
<img alt="Quantization" src="https://img.shields.io/badge/Quantization-9333EA?style=for-the-badge"/>
<img alt="RAG" src="https://img.shields.io/badge/RAG-0E7490?style=for-the-badge"/>
<img alt="Vector Search" src="https://img.shields.io/badge/Vector%20Search-0F766E?style=for-the-badge"/>
<img alt="Evaluation" src="https://img.shields.io/badge/Evaluation-475569?style=for-the-badge"/>

<h3>Cloud & Distributed Systems</h3>

<img alt="Kubernetes, Docker, Linux, Redis, Postgres, MongoDB, Kafka, Git, GitHub" src="https://skillicons.dev/icons?i=kubernetes,docker,linux,redis,postgres,mongodb,kafka,git,github&theme=dark&perline=9"/>
<br/><br/>

<img alt="gRPC" src="https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge"/>
<img alt="Redpanda" src="https://img.shields.io/badge/Redpanda-E2401B?style=for-the-badge"/>
<img alt="NATS" src="https://img.shields.io/badge/NATS-27AAE1?style=for-the-badge&logo=natsdotio&logoColor=white"/>
<img alt="Istio" src="https://img.shields.io/badge/Istio-466BB0?style=for-the-badge&logo=istio&logoColor=white"/>
<img alt="ArgoCD" src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"/>
<img alt="Milvus" src="https://img.shields.io/badge/Milvus-00A1EA?style=for-the-badge&logo=milvus&logoColor=white"/>
<img alt="Memgraph" src="https://img.shields.io/badge/Memgraph-FB6E00?style=for-the-badge"/>
<img alt="RisingWave" src="https://img.shields.io/badge/RisingWave-005EEC?style=for-the-badge"/>
<img alt="ClickHouse" src="https://img.shields.io/badge/ClickHouse-A16207?style=for-the-badge&logo=clickhouse&logoColor=white"/>

<h3>Quant & Data</h3>

<img alt="Statistical Computing" src="https://img.shields.io/badge/Statistical%20Computing-065F46?style=for-the-badge"/>
<img alt="Numerical Optimization" src="https://img.shields.io/badge/Numerical%20Optimization-047857?style=for-the-badge"/>
<img alt="Time-Series Modeling" src="https://img.shields.io/badge/Time--Series%20Modeling-059669?style=for-the-badge"/>
<img alt="Research Pipelines" src="https://img.shields.io/badge/Research%20Pipelines-0D9488?style=for-the-badge"/>
<img alt="High-Performance Data" src="https://img.shields.io/badge/High--Performance%20Data-0F766E?style=for-the-badge"/>

</div>

## 📡 Telemetry

<div align="center">

<img height="180" alt="GitHub stats" src="https://github-stats-extended.vercel.app/api?username=THEDANIIEL&show_icons=true&icon_color=A78BFA&hide_border=true&bg_color=020617&title_color=38BDF8&text_color=C9D1D9"/>
<img height="180" alt="Top languages" src="https://github-stats-extended.vercel.app/api/top-langs/?username=THEDANIIEL&layout=compact&hide_border=true&bg_color=020617&title_color=38BDF8&text_color=C9D1D9"/>

<img width="80%" alt="Contribution streak" src="https://streak-stats.demolab.com?user=THEDANIIEL&hide_border=true&background=020617&ring=38BDF8&fire=A78BFA&currStreakLabel=38BDF8&sideLabels=C9D1D9&currStreakNum=E2E8F0&sideNums=E2E8F0&dates=94A3B8"/>

<img width="100%" alt="Activity graph" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=THEDANIIEL&bg_color=020617&color=C9D1D9&line=38BDF8&point=A78BFA&area=true&hide_border=true"/>

<img alt="Profile views" src="https://komarev.com/ghpvc/?username=THEDANIIEL&style=for-the-badge&color=0E7490&label=PROFILE+VIEWS"/>

</div>

---

<p align="center"><code>&lt;|end_of_profile|&gt;</code></p>
