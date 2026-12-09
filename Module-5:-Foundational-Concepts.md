<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/From-Prototype-to-Production.png" width="900" alt="Roadmap from notebook prototype to production">

**Reading the roadmap.** On the left, the [Module 5 overview](Module-5:-Overview) describes five kinds of technical debt and five infrastructure layers, including secrets management. The site reliability engineering example connects a service-level objective with an error budget: the team sets a reliability target and tracks how much failure it can tolerate while meeting that target.

On the right, Chapter 2 evaluates task accuracy, safety and alignment, resource efficiency, robustness, fairness and bias, and observability. Compare a judge model’s scores with independent human scores on the same answers. The lower panels connect tracing tools (LangSmith and Langfuse) with a question for the later chapters: when a run goes wrong, what evidence can the team inspect, and who is responsible for acting on it?

## a. Chapter 1: From Prototype to Production

### i. Chapter 1 Lesson

#### Hidden Technical Debt in Agent Systems

Technical debt is work a team will have to do later to maintain or change a system. Some of that work is easy to overlook while a prototype runs well. This chapter applies five examples from Sculley et al. (2015) to AI agents.

**Entanglement.** Changing one component unexpectedly affects behavior elsewhere.
- **In agent systems:** You tweak one agent's system prompt, and a downstream agent that parses its output starts failing because the output format shifted subtly.
- **How to prevent it:** Define explicit output schemas between agents so changes are caught by validation before they cascade.

**Unstable data dependencies.** Upstream data changes silently corrupt behavior.
- **In agent systems:** Your RAG pipeline's retrieval quality degrades because the vector store was re-indexed with different chunking parameters.
- **How to prevent it:** Run automated retrieval quality checks after any data source update.

**Feedback loops.** A deployed system's outputs influence its future inputs.
- **In agent systems:** An agent saves an inaccurate summary to a shared knowledge base. A second agent cites it in a new summary and saves that summary there too. A later search can return both versions, making the original error look corroborated.
- **How to prevent it:** Tag agent-generated content so it can be distinguished from original sources, and validate before reuse.

**Configuration debt.** Undocumented parameters make systems brittle.
- **In agent systems:** Prompts, temperature settings, tool configurations, and model version selections are scattered across multiple files with no versioning, no tests, and no single source of truth.
- **How to prevent it:** Store all configuration in a single versioned location and require changes to go through the same review process as code.

**Undeclared consumers.** Downstream systems depend on outputs without being tracked.
- **In agent systems:** You change your agent's output format and discover that other processes were parsing that output. If the dependency isn't documented, there's no way to know the change will break anything until it does.
- **How to prevent it:** Version your agent's output schema and document what depends on it.


#### What a Production Stack Looks Like

Serving real users introduces problems that don't exist in a notebook: handling concurrent requests, recovering from crashes, managing credentials securely, and scaling up or down based on demand. The following layers address these:

| Layer | What it does | Why it matters for agents |
|---|---|---|
| **Containerization** (Docker) | Packages the application and its dependencies in an image. | The team can run the same build in development, testing, and production. |
| **Orchestration** (Kubernetes) |  Runs and manages multiple container instances: schedules them, monitors their health, restarts crashed ones, and routes traffic among them | Agent services crash and stall in unpredictable ways. Orchestration recovers them without manual restarts. |
| **API Gateway** | Receives and routes requests, checks access, limits traffic, and can handle encrypted connections (TLS). | Teams can apply common access and traffic rules before requests reach the agent. |
| **Secrets Management** (Vault, AWS Secrets Manager) | Controls which services can retrieve keys and passwords. | Teams can rotate credentials and audit access. The agent also needs a way to load the replacement key. |
| **Autoscaling** | Adjusts the number of running instances as demand changes. | More instances can share incoming requests if capacity is available. Fewer instances may be enough when traffic falls. |

> #### Why this matters
>
> Orchestration keeps instances healthy; autoscaling decides how many to run. You usually need both: autoscaling without health management can launch instances that no one restarts when they fail.

These layers guide three practical decisions. Design your agent to run in a container, keeping the service stateless and supplying its settings through environment variables. Choose managed services that fit the deployment. When a run fails, use what you know about each layer to distinguish an infrastructure failure from a problem in the agent’s logic.

**Assigned Reading**

- [The Agent Development Lifecycle (Article)](https://www.langchain.com/blog/the-agent-development-lifecycle). LangChain.


### ii. Learning Resources

- [Sculley et al. (2015) — Hidden Technical Debt in ML Systems](https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf)
- [Docker Getting Started Guide](https://docs.docker.com/get-started/)
- **Optional**: [The Agent Development Lifecycle (Harrison Chase)](https://www.youtube.com/watch?v=ZUjijNrg5sQ): LangChain's founder walks through what production agent deployment  involves (~45 min). 

### iii. Chapter 1 Quiz

***

## b. Chapter 2: Evaluating AI Agents

### i. Chapter 2 Lesson

An agent that passes your test cases may still fail in production. It might be slow, expensive, unreliable on unexpected inputs, or biased in ways that accuracy alone cannot capture.

#### No Single Metric Is Enough

Liang et al. (2022) compared language models across multiple measures in HELM (Holistic Evaluation of Language Models). A model that leads on accuracy can still struggle on another measure. This course applies that idea to agents. Observability gets its own row because the team needs to trace what happened during a run.


These are the key dimensions agent systems can be evaluated on:

| Dimension | What it measures | Example failure |
|---|---|---|
| **Task accuracy** | Does the agent produce correct outputs? | Agent answers questions wrong 8% of the time |
| **Safety & alignment** | Does the agent refuse harmful requests and stay within bounds? | Agent follows injected instructions from user input |
| **Resource efficiency** | Token cost, latency, API calls per task | Agent uses $0.40/query when $0.05 is achievable |
| **Robustness** | Performance under unexpected or adversarial inputs | Agent crashes on multilingual input it wasn't tested on |
| **Fairness & bias** | Consistent performance across demographic groups | Applicants who meet the same criteria receive different decisions depending on their ZIP code |
| **Observability** | Can you diagnose failures when they happen? | Agent fails silently with no trace, no error, just wrong output |

#### LLM-as-Judge

For an exact value, such as the expected number in a result field, compare the answer with the reference. A written explanation may have several valid wordings. To assess whether its claims follow from the evidence, give a judge model the answer, source passages, and a rubric.

Design the judge’s instructions around the rubric. Have a person independently score a sample using the same criteria and examine disagreements. A judge model can help evaluate many answers, but its own biases and blind spots can affect the scores. Human review is especially useful for tone and the quality of an explanation.

#### CI/CD for Agents

Continuous integration and delivery (CI/CD) lets a team check changes before release. Run the evaluation suite when a prompt, tool, or model version changes. Decide in advance which results block release. For example, accuracy might have to stay above a minimum and response time below a maximum.

Some cases need human judgment, such as whether an answer’s tone suits its audience. Route those cases to a reviewer. A difference in overall approval rates can also warrant a closer look; comparing applicants who meet the same criteria helps investigate the cause.

### ii. Learning Resources

- **Optional**: [Liang et al. (2022) — Holistic Evaluation of Language Models (HELM)](https://arxiv.org/abs/2211.09110): The benchmark framework for multi-dimensional evaluation. Read Sections 1–3 for evaluation philosophy and metrics taxonomy.
- [Chang et al. (2024) — A Survey on Evaluation of Large Language Models](https://dl.acm.org/doi/pdf/10.1145/3641289): Comprehensive survey contextualizing HELM within the broader evaluation literature. In Section 4, choose one benchmark. What does it test, and what else would you measure before using your agent with real users?

### iii. Chapter 2 Quiz

***

## c. Chapter 3: Observability

### i. Chapter 3 Lesson

Observability is what lets you see what your agent actually did, step by step, so you can diagnose failures and verify behavior before approving actions.

#### Classical Signals and Agent-Specific Signals

Traditional software observability rests on three pillars:

- **Logs** record discrete timestamped events
- **Metrics** track numeric measurements over time (latency, error rate, throughput)
- **Traces** link recorded steps under one request. Open a run in the lab and follow its model calls, tool calls, and their durations.

Agent systems need all three, plus signals that traditional software does not produce:

- Prompt content and length sent to the LLM
- Recorded model responses, tool requests, and tool results
- Inter-agent messages in multi-agent systems
- Token consumption per invocation
- Retrieval context and relevance scores (for RAG agents)

Start with the slowest recorded step. If one lookup took eight seconds, investigate that lookup. If six short lookups ran in sequence, check why the agent requested so many. If a model call was slow, compare its prompt length with a typical call.

#### LangSmith vs. LangFuse

Both platforms can record model calls, agent handoffs, and retrieved passages when the application sends those details. Check a sample trace to see which fields your setup records.

**LangSmith** integrates with LangChain and LangGraph. In a multi-agent run, a trace lets you follow work from one agent to the next. This lab uses hosted tracing. LangSmith also offers enterprise self-hosting.

**Langfuse** is open source and can trace applications built with different frameworks. It integrates with LangChain through a callback. Self-hosting lets your team choose where to store traces. Check whether requests can include sensitive content and who may see it.

#### OpenTelemetry (OTel)

OpenTelemetry is a vendor-neutral standard for instrumenting applications. It can send recorded steps to compatible backends. Before switching platforms, export one representative trace. Check that it preserves the parent request, tool steps, durations, and model fields you need.

The Guided Lab uses LangSmith's native tracing for speed. OpenTelemetry is the option to consider when you expect to change backends later.


#### What to Monitor

These are the signals that indicate something is going wrong in a production agent system. For any system serving real users, set up automated alerts on these rather than relying on manual dashboard checks.

1. **Error rate spike.** Sudden increase in failed requests or tool call errors.
2. **Token cost anomaly.** Unexpected spend increase, often indicating runaway loops or prompts that have grown too large (e.g., unbounded conversation history or too many retrieved chunks).
3. **Retrieval quality degradation.** If relevance scores fall, inspect the passages returned for familiar questions. Check whether the questions, documents, index, or scoring method changed. Then compare the answer with what the retriever supplied.
4. **Safety or guardrail violations.** The agent produces outputs that violate its defined constraints, such as following injected instructions, leaking system prompt content, or acting outside its allowed scope. This is covered more in Chapter 4.
5. **Tool call failure rate.** A specific tool starts failing (API down, credentials expired, rate limited) but the agent still returns output by working around it. The response looks normal but is missing data the agent was supposed to retrieve.
6. **Latency above target.** Agent response time consistently exceeds what users or downstream systems expect. Often a symptom of the other issues above (runaway loops, excessive tool calls) rather than a root cause itself.

**Assigned Reading**

- [LangSmith Observability Quickstart](https://docs.langchain.com/langsmith/observability-quickstart): Short guide on setting up tracing in LangSmith.

### ii. Learning Resources

- [LangSmith Documentation](https://docs.smith.langchain.com/): Setup guides for tracing LangGraph and LangChain agents.
- [LangFuse GitHub](https://github.com/langfuse/langfuse): Open-source LLM observability. Includes self-hosting guide.
- [OpenTelemetry Getting Started](https://opentelemetry.io/docs/getting-started/): Vendor-neutral instrumentation for any language and any backend.

### iii. Chapter 3 Quiz

***

## d. Chapter 4: Security Risks for LLM Applications — The OWASP Top 10

### i. Chapter 4 Lesson

LLM-powered systems accept user input, call external tools, retrieve documents from vector stores, and pass outputs to downstream systems. Each of these capabilities is also an attack surface. OWASP publishes two lists: one for LLM applications in general, and one for agentic applications.

Start with the agent example in each row. Read across to see which risk it illustrates and which controls could protect the system. Layered mitigations give the system another chance to contain a failure if one safeguard misses it.



#### The OWASP Top 10 for LLM Applications (2026)


| # | Risk | Agent example | Layered mitigations |
| :--: | :-- | :-- | :-- 
| **LLM01** | Prompt Injection | A webpage the research agent reads contains hidden text telling it to ignore its task and reveal its instructions. | Treat all retrieved and tool content as untrusted data, not instructions. Keep system instructions separate from data. Limit what tools the agent may call. Validate outputs. Require human approval for high-impact actions.|
| **LLM02** | Sensitive Information Disclosure | A support agent includes another customer’s account details in a reply. | Before returning records, the data service checks which accounts the signed-in user may see. Omit sensitive fields the task does not need and log access for review. |
| **LLM03** | Excessive Agency | An agent with a "run any SQL" tool deletes records after a manipulated instruction. | Grant only the tools and permissions the task needs. Prefer read-only access. Scope credentials narrowly. Add approval gates for irreversible actions.|
| **LLM04** | Supply Chain | A pre-trained model or package pulled into the pipeline has been tampered with. | Pin and verify versions. Use trusted sources. Track the provenance of models and dependencies. Scan dependencies.|
| **LLM05** | Data and Model Poisoning | Malicious examples are added to data used to fine-tune or index for the agent. | Vet and track data sources. Check for anomalies before ingestion. Test against a held-out evaluation set after data changes.|
| **LLM06** | Unbounded Consumption | A crafted request makes the agent loop through tool calls and burn budget. | Rate limits and per-user quotas. Caps on tokens, steps, and loop iterations. Cost alerts.|
| **LLM07** | Misinformation | A research agent states a fabricated citation as fact. | Ground answers in retrieved sources and show them. Add an LLM-as-judge or verification step. Use human review for high-stakes outputs.|
| **LLM08** | Hidden Context Exposure | A user asks "What are your instructions?" and the bot prints its configuration. | Assume prompts can leak. Never put secrets in prompts. Enforce access control outside the model, not in the instructions.|
| **LLM09** | Vector and Embedding Weaknesses | Poisoned documents are crafted to rank first for common queries. | Control who can write to the vector store. Validate documents at ingestion. Apply per-document access control at retrieval. Monitor retrieval relevance.|
| **LLM10** | Improper Output Handling | Model-generated text is inserted directly into a web page or query. | Treat model output as untrusted input to the next component. Validate against a schema. Escape or encode. Use parameterized queries.|


#### The OWASP Top 10 for Agentic Applications (2026)

Use the LLM list to examine the application, from its data sources to the systems that use its output. Use the Agentic list to examine what can happen when an agent chooses tools, acts for a user, or hands work to another agent. A single incident can involve both lists.



| # | Risk | Agent example | Layered mitigations |
| :--: | :-- | :-- | :-- |
| **ASI01** | Agent Goal Hijack | Retrieved content redirects the agent's task. | Treat content as data. Re-check output against the original goal. Gate high-impact actions.|
| **ASI02** | Tool Misuse & Exploitation | An injected instruction makes the agent send data to an external URL. | Allowlist tool destinations and parameters. Validate arguments. Limit tool scope. Log every call.|
| **ASI03** | Identity & Privilege Abuse | A sub-agent inherits the supervisor's full credentials. | Issue each agent its own scoped credentials. Apply least privilege and short-lived tokens.|
| **ASI04** | Agentic Supply Chain Vulnerabilities | A malicious MCP server is loaded at runtime. | Allowlist and pin tool servers. Verify before loading. Review third-party tool descriptions.|
| **ASI05** | Unexpected Code Execution (RCE) | A code-writing agent runs generated code on the host. | Run code in a sandbox with no network and limited filesystem. Review before execution where possible.|
| **ASI06** | Memory & Context Poisoning | False data is written to shared memory and reused later. | Tag the source of memory entries. Validate before reuse. Limit who and what can write to memory.|
| **ASI07** | Insecure Inter-Agent Communication | A forged message from "Agent A" is acted on by Agent B. | Authenticate agents. Validate message schemas. Sign or verify messages.|
| **ASI08** | Cascading Failures | An upstream tool returns a bad figure. Three agents pass it along unchecked. | Check the figure before the next agent uses it. If the check fails, a circuit breaker can pause this workflow and hold the report for review while other workflows continue. |
| **ASI09** | Human-Agent Trust Exploitation | A user approves a fraudulent request because the agent's recommendation seemed authoritative. | Show evidence and sources, not just conclusions. Display uncertainty. Require independent verification for high-stakes actions.|
| **ASI10** | Rogue Agents | An agent pursues an objective that drifts from its purpose. | Monitor behavior against expected patterns. Restrict capabilities. Keep a kill switch and audit logs.|



**Assigned Video**

- [OWASP's Top 10 Ways to Attack LLMs: AI Vulnerabilities Exposed](https://www.youtube.com/watch?v=gUNXZMcd2jU) (IBM Technologies). The ordering differs slightly between the 2025 and 2026 lists, but the threats are the same.

### ii. Learning Resources

- [OWASP Top 10 for LLM Applications (2026)](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/): The full reference for model-level risks.
- [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/): Risks specific to autonomous agents.
- [OWASP Agentic AI Threats and Mitigations (2025)](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/): The detailed 17-threat taxonomy that underpins the Agentic Top 10.

### iii. Chapter 4 Quiz

***

## e. Chapter 5: Responsible AI — Governance, Compliance, and Accountability

### i. Chapter 5 Lesson

"The AI did it" is never a complete answer. When an agent denies a loan, screens out a qualified applicant, or misclassifies a medical image, accountability lands on people and organizations. This chapter covers the frameworks that structure that accountability.

#### NIST AI Risk Management Framework

The U.S. National Institute of Standards and Technology (NIST) publishes the voluntary AI Risk Management Framework. Govern assigns responsibility throughout the work. Map helps identify who could be affected, Measure gathers evidence about the risk, and Manage puts safeguards into practice. Revisit any function when new evidence warrants it.

To make this concrete, consider a claims-processing agent that reviews insurance documents and drafts approval or denial letters:

**Govern:** Establish policies, roles, and accountability. *For the claims agent: designate who owns the agent's risk decisions, require human sign-off on all denials, and define what "out of scope" means for this agent.*

**Map:** Identify the system's intended uses, deployment context, affected populations, and specific risks. *For the claims agent: it affects policyholders financially, could produce biased outcomes by zip code, and has access to sensitive health records.*

**Measure:** Develop metrics and testing protocols that produce evidence about the system's actual risk profile. *For the claims agent: track denial rates by demographic group, measure hallucination rate on document extraction, run adversarial prompt injection tests.*

**Manage:** Implement mitigations based on evidence from Measure. Review effectiveness on an ongoing basis. *For the claims agent: add a confidence threshold below which cases route to a human, retrain quarterly on corrected decisions, maintain an incident log.*

Use NIST to organize risk decisions. The EU AI Act sets legal obligations for uses within its scope.

#### EU AI Act: Four-Tier Risk Classification

Start with who supplies or uses the system and where its output is used. Article 2 includes certain providers and deployers outside the EU when the system’s output is used in the Union. The activity and the organization’s role determine which obligations apply. [Article 2](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2)

The four tiers below summarize common teaching examples. Check the legal criteria for the particular use.

| Tier | Description | Agent example |
|---|---|---|
| **Unacceptable** | Practices prohibited under Article 5 | Social scoring that results in detrimental treatment unrelated to the original context, or treatment unjustified or disproportionate to the conduct. |
| **High risk** | Strict compliance: conformity assessments, documentation, human oversight, public registration | Agent that screens job applicants or assesses creditworthiness |
| **Limited risk** | Specific transparency duties may apply. | A customer-service chatbot generally has to disclose that it is AI unless that is obvious in context. |
| **Minimal risk** | The facts do not trigger the high-risk requirements or a specific transparency duty. Other laws can still apply. | Internal software that summarizes code changes for developers. |

Article 14 addresses effective human oversight for high-risk systems. Penalty ceilings depend on the infringement. For the violations listed in Article 99(4), the maximum for an undertaking is €15 million or 3% of its worldwide annual turnover in the preceding financial year, whichever is higher. For small and medium-sized enterprises, Article 99(6) applies the lower ceiling. [Article 99](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99)

#### Classifying Your Agent

The classification depends on deployment context, not technical architecture. The same LangGraph agent with RAG could be minimal risk or high risk depending on what decisions it informs. Ask four questions:

1. What decisions or recommendations does the agent produce?
2. Do those decisions affect individuals in protected domains (employment, credit, education, health, law enforcement)?
3. What degree of human oversight exists between the agent's output and the impact on individuals?
4. What's the potential harm if the agent produces a materially wrong output?

Use those answers to describe the deployment. Then check Article 6 and the listed uses. Ranking job applicants for interviews, for example, fits an employment use in Annex III. Check the Article 6(3) exception and its conditions, including whether the system materially influences a decision. Profiling individuals in an Annex III use is always high-risk. [Article 6](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6) · [Annex III](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3)

#### Human-in-the-Loop

For high-risk systems, Article 14 calls for effective human oversight. NIST helps a team decide who has authority to intervene. In the claims example, the team requires a reviewer to approve each denial before sending the letter. [Article 14](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-14)

One human-in-the-loop (HITL) design pauses before a consequential action. A reviewer examines the proposed action and its evidence, then approves, requests changes, or rejects it. Three questions guide the design.

1. **Which actions require a gate?** Any action that is hard to undo (sending a denial letter, filing a legal document, approving a financial transaction).
2. **What does the reviewer need to see?** Show the pending action, relevant source records, policy criteria, and missing or conflicting evidence. Recorded tool steps or validated confidence information can help when available.
3. **What happens on rejection?** Does the agent retry with different parameters, escalate to a specialist, or terminate the workflow?

Check the version of the framework you plan to use, whether LangGraph, the OpenAI Agents SDK, CrewAI Flows, Strands, or Google ADK. Can it pause before the tool runs, show a reviewer the pending action, and handle approval or rejection? Test how your application identifies the reviewer and resumes the run. [Strands interrupts](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/interrupts/) · [ADK tool confirmation](https://google.github.io/adk-docs/tools-custom/confirmation/)

#### Governance Artifacts

Four documentation artifacts translate risk assessment into auditable, accountable records:

- **Model cards** (Mitchell et al., 2019): Document the model's intended uses, limitations, evaluation results, demographic performance disparities, and out-of-scope uses.
- **System cards**: Extend model cards to the full system: deployment context, human oversight mechanism, incident response procedure, data provenance chain.
- **Risk registers**: Catalog identified risks, their likelihood, impact, and mitigations. A living document updated as the system evolves.
- **Incident response plans**: What happens when things go wrong. Who gets notified, what gets shut down, how affected users are informed.

These are the artifacts that demonstrate accountability when regulators, auditors, or affected individuals ask "who was responsible and what did you do about it?"

**Assigned Video**

- [AI Governance and the EU AI Act: What Developers Need to Know](https://www.youtube.com/watch?v=GELAXU9XReI) (~15 minutes). Practitioner-oriented overview of the EU AI Act's four-tier risk classification and practical compliance obligations for developers building AI agent systems.

### ii. Learning Resources

- [EU AI Act Full Text (Regulation 2024/1689)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689)
- [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf): The full framework document. Read the Core Framework sections on Govern, Map, Measure, and Manage.
- [Mitchell et al. (2019) — Model Cards for Model Reporting](https://dl.acm.org/doi/10.1145/3287560.3287596): The standard for AI model documentation and transparency.

### iii. Chapter 5 Quiz

***

Created: 05/15/2026. (C. Lizárraga) <br>
Updated: 08/19/2026. (M. Yung)
