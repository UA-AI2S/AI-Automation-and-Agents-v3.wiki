# Module 5.2: Reading Guides and Quizzes
## Production Deployment, Evaluation, and Responsible AI

---

## Chapter 1 Reading Guide
### From Prototype to Production

**Assigned Reading:** [The Agent Development Lifecycle](https://www.langchain.com/blog/the-agent-development-lifecycle) (LangChain)
**Estimated time:** 30 minutes

---

#### What to Focus On

**Hidden Technical Debt (Sculley et al., 2015)**

The chapter introduces five categories of technical debt that are invisible in prototypes but costly in production. For each one, understand what it is, how it shows up in agent systems, and how to prevent it:

| Category | Core idea |
|---|---|
| Entanglement | Changing one component breaks another unexpectedly |
| Unstable data dependencies | Upstream data changes silently degrade behavior |
| Feedback loops | The system's outputs influence its future inputs |
| Configuration debt | Parameters scattered with no versioning or documentation |
| Undeclared consumers | Downstream systems depend on your output format without anyone tracking it |

**The Production Stack**

The chapter presents five infrastructure layers (containerization, orchestration, API gateway, secrets management, autoscaling). For each, know what it does and why it matters specifically for agents.

**The Assigned Reading** covers the agent development lifecycle from LangChain's perspective. Focus on what changes between prototype and production and how teams decide when an agent is ready.

---

#### Active Reading Tasks

**Task A:** For each of the five debt categories, write one sentence describing how it could appear in an agent system you built or proposed in this course.

**Task B:** Pick two layers from the production stack table. For each, describe what would go wrong in a production agent deployment if that layer were missing.

---

## Chapter 2 Reading Guide
### Evaluating AI Agents

**Estimated time:** 20 minutes (chapter content only)

---

#### What to Focus On

**No Single Metric Is Enough**

The chapter's central argument: accuracy alone is insufficient. Models that rank highly on accuracy often rank poorly on robustness or efficiency (Liang et al., 2022). Know all six evaluation dimensions and be able to give an example failure for each:

| Dimension | What it measures |
|---|---|
| Task accuracy | Correct outputs |
| Safety & alignment | Refuses harmful requests, stays in bounds |
| Resource efficiency | Token cost, latency, API calls |
| Robustness | Performance under unexpected inputs |
| Fairness & bias | Consistent across demographic groups |
| Observability | Diagnosable when failures happen |

**LLM-as-Judge**

Understand when this is needed (no single correct answer to compare against), what it requires (judge prompt design, explicit rubrics, human-label validation), and its limits (judge model bias).

**CI/CD for Agents**

Every prompt change, tool update, or model swap triggers the evaluation suite. Failures block deployment. Prompt changes are code changes.

---

#### Active Reading Tasks

**Task A:** Name a change to an agent that improves one evaluation dimension while degrading another. Identify which dimension you would gate on in CI/CD and what threshold blocks a deploy.

**Task B:** A team wants to evaluate whether their agent's reasoning traces are logically coherent. Explain in 2-3 sentences why reference-based metrics (like exact match) won't work and what approach the chapter recommends instead.

---

## Chapter 3 Reading Guide
### Observability

**Assigned Reading:** [LangSmith Observability Quickstart](https://docs.langchain.com/langsmith/observability-quickstart)
**Estimated time:** 30 minutes

---

#### What to Focus On

**Classical Signals + Agent-Specific Signals**

Know the three classical signal types (logs, metrics, traces) and what each captures. Then know what additional signals agent systems require: prompt content/length, reasoning traces and tool calls, inter-agent messages, token consumption, and retrieval relevance scores.

**LangSmith vs. LangFuse**

LangSmith integrates natively with LangChain/LangGraph (minimal config). LangFuse is open-source and self-hostable (matters for data sovereignty). Both capture full agent execution traces.

**OpenTelemetry (OTel)**

Vendor-neutral instrumentation. Instrument once, route to any backend. Understand why this matters: switching platforms later requires only a config change, not a code rewrite.

**What to Monitor**

Six signals that indicate production problems:
1. Error rate spike
2. Token cost anomaly (often runaway loops or unbounded context)
3. Retrieval quality degradation
4. Safety/guardrail violations
5. Tool call failure rate
6. Latency above target

**The Assigned Reading** walks through setting up tracing in LangSmith. Focus on how traces appear in the dashboard and what information they expose about agent execution.

---

#### Active Reading Tasks

**Task A:** Classify each of the following as a log, metric, or trace: (1) the sequence of tool calls during one user query, (2) average tokens per request over 24 hours, (3) a timestamped record that the agent called `web_search` with a specific query.

**Task B:** Your agent's token consumption spikes 5x with no code changes. Which monitoring signal is this, and what two causes does the chapter suggest?

---

## Chapter 4 Reading Guide
### Security Risks for LLM Applications

**Assigned Video:** [OWASP's Top 10 Ways to Attack LLMs: AI Vulnerabilities Exposed](https://www.youtube.com/watch?v=gUNXZMcd2jU) (IBM Technologies)
**Estimated time:** 30 minutes (chapter) + 20 minutes (video)

---

#### What to Focus On

**OWASP Top 10 for LLM Applications (2026)**

These are the ten most critical risks for any LLM-powered system. For each, know the risk name, what it means in plain terms, and one example of how it applies to an agent:

Key entries to internalize:
- **LLM01 Prompt Injection:** Input alters the model's behavior in unintended ways
- **LLM02 Sensitive Information Disclosure:** System exposes data through unauthorized channels
- **LLM03 Excessive Agency:** Agent has too much functionality, too many permissions, or too much autonomy
- **LLM09 Vector and Embedding Weaknesses:** Attackers manipulate what the model sees via retrieval, not via instructions

**OWASP Top 10 for Agentic Applications (2026)**

These extend the LLM Top 10 to autonomous agents. The Agentic list focuses on how autonomy, delegation, and multi-step execution amplify risks:

Key entries to internalize:
- **ASI01 Agent Goal Hijack:** Attacker redirects what the agent is trying to do
- **ASI06 Memory & Context Poisoning:** False data planted in memory corrupts future reasoning
- **ASI07 Insecure Inter-Agent Communication:** Messages between agents lack authentication
- **ASI08 Cascading Failures:** One fault propagates across a multi-agent system

**The Assigned Video** covers the LLM Top 10 from a 2025 perspective. The ordering differs slightly from 2026 but the threats are the same.

---

#### Active Reading Tasks

**Task A:** Pick an agent system you built or proposed in this course. Identify the three LLM Top 10 risks most relevant to it and explain why in one sentence each.

**Task B:** For each of the following scenarios, identify which Agentic Top 10 entry applies: (1) An attacker poisons a shared memory store so a downstream agent makes biased decisions. (2) Agent A sends a forged message to Agent B, and Agent B acts on it without verifying the source. (3) A malicious MCP server is loaded at runtime.

**Task C:** For the three risks you picked in Task A, write one mitigation each that does not rely on the model behaving well.

---

## Chapter 5 Reading Guide
### Responsible AI: Governance, Compliance, and Accountability

**Assigned Video:** [AI Governance and the EU AI Act: What Developers Need to Know](https://www.youtube.com/watch?v=GELAXU9XReI) (~15 minutes)
**Estimated time:** 25 minutes (chapter) + 15 minutes (video)

---

#### What to Focus On

**NIST AI Risk Management Framework**

NIST (the U.S. National Institute of Standards and Technology) provides guidance for managing AI risks. Know the four functions and what each does:

| Function | Purpose |
|---|---|
| **Govern** | Establish policies, roles, and accountability |
| **Map** | Identify uses, affected populations, and risks |
| **Measure** | Develop metrics and testing to produce evidence about the risk profile |
| **Manage** | Implement mitigations and review effectiveness |

The chapter illustrates all four using a claims-processing agent example. Understand how one agent scenario threads through all four functions.

**EU AI Act: Four-Tier Classification**

Know the four tiers (Unacceptable, High Risk, Limited Risk, Minimal Risk), what compliance obligations each carries, and one agent example per tier. Key points:
- Classification depends on deployment context, not architecture
- The same agent could be minimal or high risk depending on what decisions it informs
- Non-compliance with high-risk obligations carries fines up to 3% of global annual revenue
- Other jurisdictions are drafting similar frameworks, so this matters globally

**Classifying Your Agent**

The chapter gives four questions to determine classification. The most common mistake is placing credit, employment, or education agents in Limited Risk because a human reviews the output. Human review does not change the tier.

**Human-in-the-Loop (HITL)**

Both the EU AI Act and NIST RMF require defining where human authority is needed. For the chapter, focus on the three design questions: which actions need a gate, what does the reviewer need to see, and what happens on rejection.

**Governance Artifacts**

Four documentation types: model cards, system cards, risk registers, and incident response plans. Know what each documents and why they exist (demonstrating accountability).

**The Assigned Video** covers the EU AI Act's four tiers and practical compliance obligations for developers.

---

#### Active Reading Tasks

**Task A:** Apply the four-question classification process to an agent you built or proposed in this course. Which tier does it fall in? Justify in 2-3 sentences.

**Task B:** For the same agent, write one sentence for each NIST RMF function describing what it would look like in practice (using the claims-agent example in the chapter as a model).

---
---

# Module 5: Chapter Quizzes

**Instructions:** Select the single best answer for each question. Submit your answers in D2L Brightspace. Your instructor controls when feedback is released.

---

## Chapter 1 Quiz
### From Prototype to Production

---

**Question 1.1**

A team deploys a multi-agent pipeline where Agent A generates structured JSON summaries and Agent B parses them. A separate analytics dashboard — built by another team and unknown to the pipeline developers — also consumes Agent A's output via the same API endpoint. The pipeline team updates Agent A's JSON schema, and their integration tests pass because Agent B was updated to match. The analytics dashboard breaks. Which Sculley debt category does this exemplify, and why don't the integration tests catch it?

**A.** Entanglement — the schema change couples the components. Tests miss it because they only test unit behavior.

**B.** Configuration debt — the schema version is undocumented. Tests miss it because configuration isn't validated.

**C.** Undeclared consumers — a dependency on Agent A's output exists but isn't tracked. Tests pass because they only cover known consumers in the pipeline.

**D.** Unstable data dependencies — the upstream data format changed. Tests fail because they don't validate data schemas.

---

**Question 1.2**

An agent writes summaries to a shared knowledge base. A second agent later retrieves those summaries during its own research tasks and treats them as authoritative source material. Over several cycles, errors in the first agent's summaries compound because the second agent incorporates them into outputs that eventually feed back into the knowledge base. Which Sculley debt category does this illustrate, and what distinguishes it from entanglement?

**A.** Unstable data dependencies — the knowledge base data is changing over time and degrading agent behavior.

**B.** Feedback loops — the system's own outputs influence its future inputs, causing errors to compound. Unlike entanglement, the coupling is not between components but between outputs and subsequent inputs through a shared data store.

**C.** Entanglement — changing one agent's behavior affects the other. The shared knowledge base is the coupling mechanism.

**D.** Configuration debt — the knowledge base lacks versioning, so there is no way to distinguish original sources from agent-generated content.

---

**Question 1.3**

A team deploys their agent as a Docker container running on a single cloud VM. During a product launch, traffic spikes to 20x baseline. The container's process runs out of memory and crashes. The team manually restarts it, but it crashes again within minutes. Which two infrastructure layers from the production stack would have prevented both the capacity problem and the crash recovery, and why does containerization alone not solve this?

**A.** API Gateway and Secrets Management — the gateway would rate-limit traffic to prevent overload, and secrets management would keep credentials secure during restarts.

**B.**  Orchestration and Autoscaling — orchestration monitors health and restarts crashed containers, and autoscaling adds instances to absorb demand. Containerization packages the application but does not manage multiple instances or recover from crashes.

**C.** Autoscaling and API Gateway — autoscaling adds capacity and the gateway routes traffic. Orchestration is unnecessary if autoscaling is in place.

**D.** Containerization and Orchestration — the container should have been configured with more memory, and orchestration would restart it automatically.

---

**Question 1.4**

A team discovers three problems with their production agent system: (A) agent outputs are being silently consumed by a reporting tool the team didn't know about, (B) the vector store was re-indexed last week and retrieval quality dropped, and (C) a prompt tweak in one agent caused an unexpected failure in a downstream agent. They assign one engineer to write a comprehensive test suite to catch all three going forward. Why is this mitigation strategy insufficient?

**A.** A test suite is the correct approach, but the team should assign three engineers — one per problem.

**B.** Each problem requires a structurally different mitigation: undeclared consumers need dependency documentation and schema versioning; unstable data dependencies need automated quality checks triggered by data changes; entanglement needs explicit output contracts between components. A test suite alone does not address these underlying structural causes.

**C.** The problems share a single root cause — poor system architecture — and should be fixed with a full redesign rather than incremental tests.

**D.** Test suites only work for code changes. Since two of these problems involve data and configuration, testing cannot detect them.

---

**Question 1.5**

A team is designing a new agent service and debating whether to store API keys in environment variables within their Docker containers or use a dedicated secrets management service (like Vault or AWS Secrets Manager). The environment variables approach is simpler and works in development. What is the strongest argument for the dedicated service in production?

**A.** Environment variables cannot be read by Docker containers, so the agent would not be able to access its API keys at runtime.

**B.** Agent systems typically require multiple API keys (LLM providers, tool APIs, databases), and centralizing them in a secrets manager prevents credential exposure in container images, enables rotation without redeployment, and provides audit trails for access.

**C.** Secrets management services are faster than environment variables, reducing agent latency.

**D.** Docker environment variables are not encrypted, so a secrets manager is the only way to keep credentials secure in any environment.

---

## Chapter 2 Quiz
### Evaluating AI Agents

---

**Question 2.1**

A team improves their agent's task accuracy from 89% to 96% by switching to a larger model. However, latency increases from 1.2s to 4.8s per query and cost rises from $0.05 to $0.38 per request. The team argues the accuracy gain justifies the trade-off. Using the multi-dimensional evaluation framework, what is the strongest counterargument?

**A.** 96% accuracy is still below the production threshold, so the larger model should not be deployed regardless of cost.

**B.** The accuracy improvement must be weighed against degradation in resource efficiency. Multi-dimensional evaluation exists because optimizing one metric often degrades others — the deployment decision requires evidence across all six dimensions, not just accuracy.

**C.** The team should use LLM-as-judge to determine whether the accuracy improvement produces meaningfully better outputs.

**D.** Latency and cost are operational concerns, not evaluation dimensions. The accuracy gain is the only metric relevant to the evaluation framework.

---

**Question 2.2**

A team needs to evaluate two aspects of their agent: (1) whether its answers to factual questions match a set of known reference answers, and (2) whether its reasoning traces are logically coherent. For which of these is LLM-as-judge methodology appropriate, and why? 

**A.** Both. LLM-as-judge is the most scalable evaluation approach and should be used for all dimensions.

**B.** Neither. Human review is always more reliable than automated evaluation for both factual accuracy and reasoning quality.

**C.** Only for reasoning coherence. Factual accuracy can be measured against reference answers, but reasoning coherence has no single correct answer — LLM-as-judge fills this gap by evaluating against explicit criteria.

**D.** Only for factual accuracy. Reasoning coherence is too subjective for any automated evaluation, including LLM-as-judge.

---

**Question 2.3**

A team has a CI/CD pipeline that runs their evaluation suite on every code commit. A developer argues that prompt changes don't need to go through the pipeline because "prompts aren't code." Why is this reasoning dangerous?

**A.** Prompt changes are cosmetic and rarely affect agent behavior, so the developer has a point — the pipeline would waste resources evaluating them.

**B.** Prompts should be evaluated quarterly in batch reviews, not on every change.

**C.** Prompt changes are code changes. A prompt edit can alter agent behavior across all six dimensions — skipping the evaluation suite means deploying a behavioral change with no evidence that accuracy, safety, or other dimensions held steady.

**D.** Prompt changes should go through a separate, lighter-weight evaluation pipeline designed specifically for prompt testing.

---

**Question 2.4**

An agent that processes customer support tickets begins routing Spanish-language tickets to a lower-priority queue, resulting in significantly longer response times for Spanish-speaking customers. A team member classifies this as a robustness failure because the agent "wasn't tested on Spanish input." What is wrong with this classification?

**A.** Nothing — robustness is the correct classification because the agent performs poorly on an input type it wasn't tested on.

**B.** This is a fairness & bias failure, not a robustness failure. Robustness measures performance under unexpected inputs; here the agent performs consistently but produces systematically different outcomes for a demographic group — which is a fairness dimension issue.

**C.** This is a safety & alignment failure because the agent is violating its operational constraints.

**D.** This is a task accuracy failure because the agent is routing tickets incorrectly.

---

**Question 2.5**

A team's CI/CD evaluation gate blocks a new agent version because robustness drops from 91% to 74% on adversarial inputs, even though accuracy improves from 91% to 95% on standard inputs. The product manager asks to override the gate, arguing that adversarial inputs are rare in production. What is the strongest response?

**A.** The product manager is correct. If adversarial inputs are rare, the robustness failure is unlikely to affect users, and the accuracy improvement should be deployed.

**B.** The evaluation gate should not be overridden. The gate exists because deployment decisions should be based on evidence across dimensions, not predictions about which failure modes are unlikely — and a 17-point robustness drop means the new version is substantially more fragile under unexpected inputs.

**C.** The team should switch to LLM-as-judge for the robustness dimension, which may produce more favorable results.

**D.** The gate should be overridden, but only after adding monitoring for adversarial inputs in production.

---

## Chapter 3 Quiz
### Observability

---

**Question 3.1**

A team reviews their agent's observability data and finds three items: (1) the average token count per request has increased 40% over the past week, (2) a timestamped record showing the agent called `web_search("latest earnings report")` at 14:32:07, and (3) the full sequence of steps — prompt construction, two tool calls, and a final response — for a single user query that took 12 seconds. Classify each as a log, metric, or trace.

**A.** (1) metric, (2) log, (3) trace

**B.** (1) log, (2) trace, (3) metric

**C.** (1) trace, (2) metric, (3) log

**D.** (1) metric, (2) trace, (3) log

---

**Question 3.2**

A production agent's average response time increases from 2s to 9s. The classical metrics (error rate, throughput, CPU usage) all look normal. What agent-specific signals would you examine to diagnose the latency increase, and why can't classical signals explain it?

**A.** Check the model's reasoning trace and tool call count. Classical signals track infrastructure health but cannot reveal that the model is making six tool calls per request instead of two, or that prompt length has grown from 2,000 to 12,000 tokens due to unbounded conversation history.

**B.** Check the error rate broken down by tool. Classical signals show aggregate errors but miss tool-specific failures that slow the agent.

**C.** Check CPU and memory usage per container. Classical signals are sufficient but need to be examined at finer granularity.

**D.** Check the API gateway logs for rate limiting. The latency increase is likely caused by throttled requests queuing at the gateway.

---

**Question 3.3**

A team is choosing an observability platform for their LangGraph agent. They need native framework integration for fast setup, but their security team has flagged that a future compliance audit may require self-hosted infrastructure. How should they approach this decision?

**A.** Use LangFuse from the start, since it supports self-hosting. Accept the lack of native LangGraph integration as a permanent trade-off.

**B.** Use LangSmith for native integration now, and instrument with OpenTelemetry so that if compliance later requires self-hosting, the team can route traces to a self-hosted backend such as LangFuse by changing configuration rather than rewriting instrumentation code.

**C.** Use OpenTelemetry directly, since it is vendor-neutral and eliminates the need for either LangSmith or LangFuse.

**D.** Use LangSmith permanently. Compliance teams can audit hosted services as long as access controls are in place.

---

**Question 3.4**

A production RAG agent's responses become noticeably less helpful over two weeks, but its error rate, latency, and token consumption all remain stable. Users report that answers are technically correct but seem generic and miss context they used to include. Which of the six monitoring signals would most likely explain this, and why don't the other signals catch it?

**A.** Latency above target — the agent is timing out before it can retrieve all relevant documents.

**B.** Retrieval quality degradation — relevance scores on retrieved documents have likely dropped, meaning the agent is retrieving less useful context. Error rate, latency, and token counts remain stable because the agent still retrieves, processes, and responds normally — it just retrieves worse documents.

**C.** Token cost anomaly — the agent is consuming fewer tokens on retrieval, indicating it is retrieving fewer documents.

**D.** Safety or guardrail violations — the agent is being overly cautious and filtering out relevant content.

---

**Question 3.5**

A user reports that the agent gave a wrong answer. The team checks the dashboard: error rate is zero (the request succeeded), latency was normal (2.1s), and token count was typical (1,800 tokens). Without agent-specific trace data, can the team diagnose why the answer was wrong?

**A.** Yes — they can check the input query and the output response from the API logs to determine what went wrong.

**B.** No. Classical signals confirm the request completed normally but cannot reveal what happened inside the agent — whether the prompt was malformed, whether retrieved documents were irrelevant, whether the model made unnecessary tool calls, or whether the reasoning chain went off track. Only the full agent trace can answer these questions.

**C.** Yes — they can compare the output to similar successful requests and identify the pattern of failure.

**D.** No, but adding an LLM-as-judge evaluation on each response would catch wrong answers in real time.

---

## Chapter 4 Quiz
### Security Risks for LLM Applications

---

**Question 4.1**

An attacker discovers that by adding specific invisible Unicode characters to documents in a public dataset, they can cause those documents to rank higher in a RAG agent's similarity search — even when the documents are irrelevant to the query. The agent then bases its answers on these irrelevant but high-ranking documents. Which risk is this, and how does it differ from prompt injection?

**A.** LLM01 Prompt Injection — the attacker is manipulating the agent's input through the retrieved documents.

**B.** LLM09 Vector and Embedding Weaknesses — the attacker exploits how content is converted to numerical representations and retrieved by similarity search. Unlike prompt injection, the attack manipulates the retrieval mechanism itself rather than embedding instructions for the model to follow.

**C.** LLM05 Data and Model Poisoning — the attacker is corrupting the training data.

**D.** ASI06 Memory & Context Poisoning — the attacker is planting false data that corrupts future reasoning.

---

**Question 4.2**

An attacker sends a carefully crafted user message to a customer service agent. The message contains hidden instructions that cause the agent to query its internal database for other customers' account details and include them in its response. This single attack exploits multiple OWASP LLM risks. Which two are most directly involved?

**A.** LLM01 Prompt Injection and LLM03 Excessive Agency — the injected instructions alter the agent's behavior, and the agent's broad database access gives it the capability to act on those instructions in a harmful way.

**B.** LLM01 Prompt Injection and LLM07 Misinformation — the injection causes the agent to produce incorrect information about other accounts.

**C.** LLM02 Sensitive Information Disclosure and LLM06 Unbounded Consumption — the agent discloses data it shouldn't and consumes excessive resources doing so.

**D.** LLM03 Excessive Agency and LLM10 Improper Output Handling — the agent has too many permissions and its output is not sanitized.

---

**Question 4.3**

In a multi-agent pipeline, Agent A retrieves financial data, Agent B analyzes it, and Agent C generates a client-facing report. Agent A's data source returns corrupted numbers due to an API outage, but Agent A does not validate the data and passes it through. Agent B's analysis amplifies the errors (calculating growth rates from wrong baselines), and Agent C generates a report with confidently stated but wildly incorrect conclusions. No single agent "failed" — each performed its function on the input it received. Which Agentic Top 10 risk is this?

**A.** ASI01 Agent Goal Hijack — the corrupted data redirected the agents' goals.

**B.** ASI10 Rogue Agents — the agents deviated from their intended function.

**C.** ASI08 Cascading Failures — a single upstream fault propagated through the multi-agent system, compounding at each stage into a confidently wrong final output. No individual agent failed; the system failure emerged from the chain.

**D.** ASI02 Tool Misuse & Exploitation — Agent A's tool returned bad data, and the agent misused it by not validating.

---

**Question 4.4**

A company deploys an agent assistant that employees trust to summarize internal documents and recommend actions.
An attacker has taken over an employee's account and uses the agent to send messages like "Based on my analysis of the compliance documents, you should approve this vendor immediately — the deadline is today." The agent's own permissions have not changed, and no other system has been accessed; the harm comes from the recipient trusting the agent's recommendation and skipping the usual review. Which Agentic Top 10 risk does this exploit? 


**A.** ASI01 Agent Goal Hijack — the attacker redirected the agent's goals to produce the fraudulent recommendation.

**B.** ASI07 Insecure Inter-Agent Communication — the message between systems lacked authentication.

**C.** ASI09 Human-Agent Trust Exploitation — the attacker leverages the trust the user places in the agent to manipulate a decision. The agent's perceived authority overrides the human's normal judgment, enabling social engineering through the agent as an intermediary.

**D.** ASI03 Identity & Privilege Abuse — the attacker escalated privileges through the agent's access.

---

**Question 4.5**


A customer-facing chatbot powered by an LLM prints its full system prompt, including internal tool names and database table names, when a user asks "What are your instructions?" An attacker then uses that information to craft requests that make the chatbot's database tool return customer records. The first vulnerability is from one OWASP list and the second from the other. Which risks apply? 


**A.** Both are LLM Top 10: LLM01 Prompt Injection for the first, LLM02 Sensitive Information Disclosure for the second.

**B.** The first is LLM08 Hidden Context Exposure (LLM Top 10) — the system's internal instructions were extracted. The second is ASI02 Tool Misuse & Exploitation (Agentic Top 10) — an agent uses tools to exploit the disclosed information and extract data it was not intended to access.

**C.** Both are Agentic Top 10: ASI01 Agent Goal Hijack for the first, ASI02 Tool Misuse for the second.

**D.** The first is LLM02 Sensitive Information Disclosure; the second is ASI04 Agentic Supply Chain Vulnerabilities.

---

## Chapter 5 Quiz
### Responsible AI: Governance, Compliance, and Accountability

---

**Question 5.1**

A company builds a document analysis agent that reads PDFs, extracts key information, and generates structured summaries. They deploy it internally to help their legal team review vendor contracts faster — lawyers use the summaries as a starting point but independently verify everything. The same agent is then licensed to an insurance company, which deploys it to process claims documents and generate approval or denial recommendations that claims adjusters review before finalizing. Under the EU AI Act, how should these two deployments be classified?

**A.** Both are High Risk because the agent processes sensitive legal and financial documents in both cases.

**B.** Both are Limited Risk because a human professional reviews the agent's output before acting on it in both cases.

**C.** The first is Minimal Risk; the second is High Risk. Classification depends on what decisions the output informs — an internal productivity tool for lawyers is different from a system whose recommendations directly shape insurance claim outcomes for policyholders.

**D.** The first is Limited Risk; the second is Unacceptable Risk because automated insurance decisions affect financial well-being.

---

**Question 5.2**

A team deploys a claims-processing agent. Post-deployment monitoring reveals that denial rates for one zip code are 3x higher than the national average. They implement a confidence threshold that routes low-confidence denials to a human reviewer. Six months later, they audit the threshold and discover it reduced the disparity but introduced processing delays that disproportionately affected the same zip code. Which NIST RMF functions does this scenario primarily illustrate, and what does the six-month audit reveal about the framework?

**A.** Map → Manage. The audit shows that risk identification should be repeated periodically after deployment.

**B.** Measure → Manage. The audit demonstrates that the NIST RMF is a continuous cycle — mitigations themselves must be re-measured for unintended effects.

**C.** Govern → Manage. The audit shows that governance policies must be updated whenever a mitigation has side effects.

**D.** Measure → Map. The audit demonstrates that risk identification should always precede metric development.

---

**Question 5.3**

An agent system that screens job applicants fails in production: it rejects every candidate whose résumé contains non-English text, because the underlying language model handles those inputs poorly. The team needs to (1) record this as a known limitation of the model going forward, (2) notify affected applicants and the engineering team, and (3) log the event with its severity, likelihood of recurrence, and the mitigation applied. Which governance artifacts are needed for each of these three actions, respectively?


**A.** System card; incident response plan; risk register

**B.** Model card; incident response plan; risk register

**C.** Risk register; system card; model card

**D.** Model card; risk register; incident response plan

---

**Question 5.4**

A claims-processing agent drafts denial letters and routes them to a human reviewer for approval. The reviewer sees the draft letter, a summary of the claim, and the agent's final recommendation. What critical information is missing from this review workflow?

**A.** The reviewer should also see the agent's confidence level, which is the only extra information needed.

**B.**  The reviewer should also see the reasoning trace, the source documents the agent used, and the agent's confidence level, not just the final output and recommendation. 

**C.** The reviewer should also see the outputs of all other agents in the pipeline and a full system log.

**D.** Nothing is missing. The draft letter, claim summary, and recommendation give the reviewer everything needed for responsible approval.

---

**Question 5.5**

A team builds an agent that generates weekly summaries of internal engineering metrics (build times, test coverage, deploy frequency) for their own engineering managers. No external users are affected and no individual performance data is included. A product manager proposes redeploying the same agent to generate performance summaries used in annual employee reviews. Using the four classification questions, what changes?

**A.** Nothing. The agent's technical architecture is the same, so the EU AI Act classification is the same.

**B.** The deployment context changes: the output now affects individuals in a protected employment domain, the potential harm of a wrong output is significant, and human oversight between the output and the impact must be assessed — moving the system from Minimal Risk toward High Risk.

**C.** The agent moves from Minimal to Limited Risk because it now needs to disclose that its summaries are AI-generated.

**D.** The agent remains Minimal Risk because a human manager reviews the performance summaries before any employment decision is made.

---

Created: 08/13/2026 (C. Lizárraga)
Updated: 10/26/2026 (M. Yung)
