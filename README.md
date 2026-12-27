<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-still.png">
  <img src="assets/banner.webp" width="100%" alt="I build the infrastructure AI agents run on. Avi Elbaz, GenAI Engineer. A row of glowing agents light up one after another as signals reach them.">
</picture>
</p>

An AI agent that works in a demo still needs a lot around it before people can rely on it: safe access to tools, a point where a person can step in, and a record of what it did and why. When several agents work together, they need coordination too.

I build that part, as a GenAI engineer at Amdocs in Israel.

Reach me on [LinkedIn](https://www.linkedin.com/in/avielbbaz) or at [avielbbaz@gmail.com](mailto:avielbbaz@gmail.com)

## What I work on

- **Agent harness.** The layer around the model. I keep domain knowledge separate from agent code, so each can change on its own.
- **Delegation.** Letting agents hand work to coding agents in the IDE, and to each other over A2A.
- **Human in the loop.** Deciding when an agent can carry on alone and when a person should step in.
- **Orchestration.** Running agents in parallel when they're independent, and coordinating them when they're not.
- **Tool access.** Connecting agents to tools and services securely, with MCP.
- **Observability.** Showing what each agent did, so problems get found and fixed sooner.
- **Data pipelines.** Real-time processing that feeds analytics and ML.

## Public projects

### [X crawler](https://github.com/AviElbaz7/Crawler-For-X)

Collects posts from X by hashtag or by account within a date range, plus follower lists. I built it in a research lab at Ben-Gurion University, where it gathered 300K+ tweets for language analysis. SCE later adopted it for its students.

### [Spell checker](https://github.com/AviElbaz7/Spell-Checker---NLP)

Weighs how likely each typo is against how well the word fits the sentence. Written from scratch with a noisy channel model and an n-gram language model.

It turns "She defenitely has a good sence of humor" into "she definitely has a good sense of humor".

### [Network speed test](https://github.com/AviElbaz7/Client-Server)

The client finds a server on the local network by itself, then measures parallel TCP and UDP downloads.

### [K-Means on Spark](https://github.com/AviElbaz7/k-means-pyspark)

Clustering written as map and reduce steps on Spark, without a ready-made clustering library.

## Tools I use

**Agents:** LangGraph, LangChain, MCP, A2A, RAG, Langfuse, OpenTelemetry<br>
**Backend:** Python, FastAPI, GraphQL, Docker, Kubernetes, PostgreSQL, MongoDB<br>
**Data and cloud:** AWS, PySpark, Snowflake, pgvector, Pandas, Azure AI Foundry

## Background

- **Amdocs**, R&D Software Engineer, GenAI & Algorithms, since April 2025
- **Cyber Research Lab, Ben-Gurion University**, Data Engineer, June 2024 to March 2025
- **Ben-Gurion University**, B.Sc. Data Science & Engineering, GPA 88

Opinions here are my own.
