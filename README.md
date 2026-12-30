<h1 align="center">Yuri Dizon</h1>

<p align="center">
  <strong>Senior AI Full-Stack Engineer</strong><br>
  LLM evaluation · Retrieval-augmented generation · AI agents
</p>

<p align="center">
  Quezon City, Philippines &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yuri-dizon-45">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/yuri-dizon-45?tab=repositories">Repositories</a>
</p>

I’ve spent nine years building SaaS products and cloud services. Today I build AI assistants and test how they behave in real workflows. For a policy assistant, that means checking whether the cited policy supports the answer. For an agent handling refunds, it means verifying that each approved refund happens exactly once.

## Selected work

### HR policy assistant

I led four engineers in building an assistant that searches HR policies by tenant, employee role, and policy version. Combining PostgreSQL full-text search with pgvector raised the share of answers backed by citations **from 78% to 91%** across 400 test questions.

### Code repair benchmark

I wrote **72 Python and TypeScript tasks** to evaluate how well models fix code. Running pytest and Vitest in parallel Docker containers on Google Cloud Run cut evaluation time **from 84 to 29 minutes per model**.

### Order management simulator

I built a simulator with Node.js and Express to test how agents handle orders. By comparing LangSmith traces of tool calls with PostgreSQL records, I could flag duplicate refunds and spot actions taken without approval.

### Billing API

I used idempotency keys to prevent duplicate charges on retries. Cursor pagination and a composite index on account and date brought **p95 latency down from 1.8 seconds to 620 milliseconds**.

## Tools I use

| Area | Technologies |
| :--- | :--- |
| AI and evaluation | LangGraph, LlamaIndex, LangSmith, Ragas, PyTorch |
| Languages | Python, TypeScript, Java, SQL |
| Web and APIs | FastAPI, Node.js, React, Next.js, Spring Boot |
| Data and search | PostgreSQL, pgvector, Redis, Elasticsearch, Pinecone |
| Cloud and delivery | AWS, Azure, Google Cloud Run, Docker, Kubernetes, Terraform, GitHub Actions |

---

If you’re working on retrieval quality or testing AI agents, I’d love to [compare notes on LinkedIn](https://www.linkedin.com/in/yuri-dizon-45).
