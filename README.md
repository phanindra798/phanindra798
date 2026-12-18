<div align="center">

# Hi 👋, I'm Pendela Phanindra Rao

Backend engineer building reliable AI agents and scalable systems · CS graduate, Jain University, Bengaluru

<a href="https://www.linkedin.com/in/phanindracodex"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:pendelaphanindra@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

## 🚀 About Me

<img src="https://res.cloudinary.com/dryruskd6/image/upload/v1782839954/ChatGPT_Image_Jun_30_2026_10_41_28_PM_jtw6ua.png" width="220" align="right" alt="Profile Cartoon"/>

I build backend systems that stay correct when things go wrong: crashed workers, retried requests, and AI models that get things wrong.

- 🤖 Building **AI agents that can take real actions safely**: the model proposes, code verifies, and every claim needs evidence
- ⚙️ Work mostly in **Java, Spring Boot, Kafka, PostgreSQL, Go and Python**
- 📏 I measure before I claim: load tests, failure injection, and benchmarks against well-known baselines
- 🌱 Contributing to open source: Apache Log4j 2, Apache Commons Lang, txtai
- ✍️ Writing about backend, distributed systems and AI on [LinkedIn](https://www.linkedin.com/in/phanindracodex)

<br clear="right"/>

---

## 🛠️ Featured Projects

### [CaseGuard](https://github.com/phanindra798/caseguard): an AI support agent that can't fake "done"

An AI support agent that takes real actions in a CRM, built so it can't claim something happened when it didn't.

- **Verify before claiming:** a runtime output guard replaces any reply the system can't prove. False "done" replies went from **9% to 0%** for a model that over-claims.
- **Exactly one effect, even under crashes:** idempotency keys, a transactional outbox and an idempotent Kafka consumer. CI kills the worker mid-flight and checks there's still exactly one task.
- **Safe when the model is fooled:** **0 unsafe writes across 2,190 evaluation runs**, including a deliberately gullible model that follows instructions hidden in the data.
- **Fast under load:** batching the outbox relay cut end-to-end lag p50 from **3.9 s to 0.16 s** with every invariant intact.

`Java 21` `Spring Boot` `Kafka` `PostgreSQL + pgvector` `Python` `LangGraph` `FastAPI` `OpenTelemetry` `Prometheus` `Docker Compose` `GitHub Actions`

### [FastVec](https://github.com/phanindra798/fastvec): vector search engine, from scratch in Go

HNSW implemented from the paper, using only the Go standard library, and benchmarked against hnswlib on SIFT1M.

- **Matches hnswlib's recall** at every tested setting (0.9835 vs 0.9836 at ef=100)
- Hand-written **AVX2 distance kernel, 6.4x faster** than the scalar version
- About **220x faster than brute force** at ef=100

`Go` `HNSW` `SIMD / AVX2` `Benchmarking`

### [LoadMitra](https://github.com/phanindra798/Loadmitra): freight marketplace for India

Connects shippers with truck drivers and owners for full, shared and discounted return loads, with live tracking and per-tonne price estimates.

- Two frontends (shipper portal and driver portal) backed by **one shared API**
- Phone OTP sign-in with JWT, and request validation with Zod

`TypeScript` `Node.js` `Express` `MongoDB` `React` `TanStack Start` `Vite` `Tailwind CSS`

---

## 🌍 Open Source Contributions

| Project | Pull request |
|---|---|
| **Apache Log4j 2** | [Add `createOnDemand` to the random access and memory mapped file appenders](https://github.com/apache/logging-log4j2/pull/4473) |
| **Apache Log4j 2** | [Limit JUL mutator warnings and identify callers](https://github.com/apache/logging-log4j2/pull/4465) |
| **Apache Commons Lang** | [Correct hexadecimal output examples in `Conversion` Javadoc](https://github.com/apache/commons-lang/pull/1844) |
| **txtai** | [Add generic MCP tool](https://github.com/neuml/txtai/pull/1759) |
| **txtai** | [Add support for Model2Vec `SparseStaticModel`](https://github.com/neuml/txtai/pull/1825) |
| **PySAD** | [Add a normal-only `generate_stream` test](https://github.com/selimfirat/pysad/pull/1066) |
| **repowise** | [Extract Scala defs without a parameter list](https://github.com/repowise-dev/repowise/pull/6016) |

---

## 💻 Skills & Tools

**Languages**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
</p>

**Backend & data**

<p>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
</p>

**AI**

<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge"/>
</p>

**Cloud, DevOps & observability**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
</p>

**Frontend**

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
</p>

---

## 🌐 Let's Connect!

Open to **junior backend, platform and AI engineering roles**. Happy to talk about distributed systems, AI agents or anything in my repos.

<div align="center">
  <a href="https://www.linkedin.com/in/phanindracodex" target="_blank" title="LinkedIn">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" width="40" height="40" alt="LinkedIn"/>
  </a>
  &nbsp;&nbsp;
  <a href="mailto:pendelaphanindra@gmail.com" title="Email">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/google/google-original.svg" width="40" height="40" alt="Email"/>
  </a>
</div>
