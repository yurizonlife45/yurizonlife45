<h1 align="center">Yuri Dizon</h1>

<p align="center">
  <strong>Senior AI Full-Stack Engineer</strong> · Quezon City, Philippines<br>
  LLM evaluation · Retrieval-augmented generation · AI agents
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yuri-dizon-45"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/yuri-dizon-45?tab=repositories"><img src="https://img.shields.io/badge/Repositories-172B43?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Repositories"></a>
</p>

I’ve spent nine years building SaaS products and cloud services. Today I build AI assistants and test how they behave in real workflows. For a policy assistant, that means checking whether the cited policy supports the answer. For an agent handling refunds, it means verifying that each approved refund happens exactly once.

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,java,pytorch,fastapi,nodejs,react,nextjs,postgres,redis,docker,kubernetes,aws,azure,gcp,githubactions&amp;perline=8&amp;theme=dark" alt="Python, TypeScript, Java, PyTorch, FastAPI, Node.js, React, Next.js, PostgreSQL, Redis, Docker, Kubernetes, AWS, Azure, Google Cloud, GitHub Actions" width="420">
</p>

| Focus | Tools |
| :--- | :--- |
| AI and evaluation | LangGraph, LlamaIndex, LangSmith, Ragas, PyTorch |
| Languages and APIs | Python, TypeScript, Java, SQL, FastAPI, Node.js, Spring Boot |
| Frontend | React, Next.js |
| Data and search | PostgreSQL, pgvector, Redis, Elasticsearch, Pinecone |
| Cloud and delivery | AWS, Azure, Google Cloud Run, Docker, Kubernetes, Terraform, GitHub Actions |

## Selected work

### HR policy assistant

I led four engineers in building an assistant that searches HR policies by tenant, employee role, and policy version. Combining PostgreSQL full-text search with pgvector raised the share of answers backed by citations **from 78% to 91%** across 400 test questions.

### Code repair benchmark

I wrote **72 Python and TypeScript tasks** to evaluate how well models fix code. Running pytest and Vitest in parallel Docker containers on Google Cloud Run cut evaluation time **from 84 to 29 minutes per model**.

### Order management simulator

I built a simulator with Node.js and Express to test how agents handle orders. By comparing LangSmith traces of tool calls with PostgreSQL records, I could flag duplicate refunds and spot actions taken without approval.

### Billing API

I used idempotency keys to prevent duplicate charges on retries. Cursor pagination and a composite index on account and date brought **p95 latency down from 1.8 seconds to 620 milliseconds**.

## GitHub stats

<p align="center">
  <a href="https://github.com/yuri-dizon-45?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fyuri-dizon-45&amp;query=%24.public_repos&amp;style=flat-square&amp;label=Public%20repos&amp;labelColor=172B43&amp;color=0369A1" alt="Public repos"></a>
  <a href="https://github.com/yuri-dizon-45?tab=repositories"><img src="https://img.shields.io/github/stars/yuri-dizon-45?affiliations=OWNER&amp;style=flat-square&amp;label=Stars%20earned&amp;labelColor=172B43&amp;color=0F766E" alt="Stars earned"></a>
  <a href="https://github.com/yuri-dizon-45?tab=followers"><img src="https://img.shields.io/github/followers/yuri-dizon-45?style=flat-square&amp;label=Followers&amp;labelColor=172B43&amp;color=0369A1" alt="Followers"></a>
</p>

<p align="center">
  <a href="https://github.com/yuri-dizon-45"><img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=yuri-dizon-45&amp;days=30&amp;custom_title=Contributions%20over%20the%20last%2030%20days&amp;bg_color=101C2D&amp;color=BFD3E8&amp;title_color=E6F1FF&amp;line=38BDF8&amp;point=5EEAD4&amp;area=true&amp;area_color=0EA5E9&amp;hide_border=true&amp;radius=10&amp;height=260" alt="Yuri Dizon’s GitHub contributions over the last 30 days" width="100%"></a>
</p>

---

[View my GitHub activity](https://github.com/yuri-dizon-45) · [Browse repositories](https://github.com/yuri-dizon-45?tab=repositories) · [Connect on LinkedIn](https://www.linkedin.com/in/yuri-dizon-45)
