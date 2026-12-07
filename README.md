### Eran Hachmon

Hands-on software engineer, designing and delivering distributed systems, real-time data pipelines
and LLM agents in production. Years of experience in Java, C#, C++ and Node.js. For over a year I
have built everything with AI coding agents such as Claude Code, owning the entire SDLC: design,
review, testing, CI, deployment and operation.

**LLM apps, live**

- [loan-analyzer](https://github.com/erancha/loan-analyzer) — Hebrew agent for deciding on a
  loan: the model leads the conversation, code computes every number and bounds the advice.
  LangGraph, MCP, FastAPI, React; Docker on EC2.
- [Summaries.AI](https://github.com/erancha/Summaries.AI-public) — several people and one LLM in a
  single live chat, with RAG over uploaded PDFs, MCP tool calls and Stripe-paid credits. Node.js
  Lambdas on AWS.
- [meters-tracker](https://github.com/erancha/meters-tracker) — a vision model reads water and
  power meters from photos; each apartment is billed with an emailed PDF. Serverless AWS.
- [diet-tracker](https://github.com/erancha/diet-tracker) — diet coach whose LLM answers from the
  program's documents and your own meals, debriefs a heavy day and recaps each week. Serverless AWS.

**LLM apps, deployment-ready**

- **Multi-agent over A2A:** [home-finance-agent](https://github.com/erancha/home-finance-agent)
  reviews a household's monthly card spending by asking card agents over the A2A protocol:
  [amex-agent](https://github.com/erancha/amex-agent) (Java, Spring AI) and
  [cal-agent](https://github.com/erancha/cal-agent) (Python).
- [field-service-management](https://github.com/erancha/field-service-management) — LLM triage chat
  over the agency's knowledge base that resolves an issue or books a technician's visit. One
  command deploys it, locally or to EC2.
  [Playable demo](https://erancha.github.io/field-service-management/demo.html).

**Distributed systems and data**

- [springboot-kafka-flink-postgres-minio-pipeline](https://github.com/erancha/springboot-kafka-flink-postgres-minio-pipeline)
  — Spring Boot → Kafka → Flink → Postgres and object storage: exactly-once reasoning, idempotent
  upserts, dead-letter routing.
- [algorithm-controller](https://github.com/erancha/algorithm-controller) — C++ controller that
  spreads wafer-inspection jobs across compute nodes reading from shared memory.
- [RENTracker](https://github.com/erancha/RENTracker-public) — multi-tenant serverless SaaS for
  landlords and tenants, with live WebSocket updates. Node.js Lambdas.
- [EncNotes](https://github.com/erancha/EncNotes-public) — notes encrypted with each user's own KMS
  key, pushed live to the user's other devices. Node.js Lambdas.

[LinkedIn](http://www.linkedin.com/in/eran-hachmon)
