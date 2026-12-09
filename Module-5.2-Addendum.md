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

Prototype tests can miss five kinds of technical debt that become costly in production. For each one, identify what it is, how it appears in an agent system, and how to prevent it.

| Category | Core idea |
|---|---|
| Entanglement | Changing one component breaks another unexpectedly |
| Unstable data dependencies | Upstream data changes silently degrade behavior |
| Feedback loops | The system's outputs influence its future inputs |
| Configuration debt | Parameters scattered with no versioning or documentation |
| Undeclared consumers | Downstream systems depend on your output format without anyone tracking it |

**The Production Stack**

The chapter presents five infrastructure layers (containerization, orchestration, API gateway, secrets management, autoscaling). For each, know what it does and why it matters specifically for agents.

**The assigned reading** describes the agent development lifecycle. Look for how a team tests an agent before release. Then find one observation from a production run that could become a test for the next version.

---

#### Active Reading Tasks

**Task A:** For each of the five debt categories, write one sentence describing how it could appear in an agent system you built or proposed in this course.

**Task B:** Pick two layers from the production stack. For each, describe its job and one problem users could encounter if nothing in the deployment did that job.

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

When several answers could be correct, an LLM judge can score them against a rubric. Look at how the judge prompt describes the criteria, how its scores compare with human ratings, and where the judge model’s bias could affect a score.

**CI/CD for Agents**

Set release criteria for changes to prompts, tools, and models. Decide which failures block release and which cases need human review.

---

#### Active Reading Tasks

**Task A:** Name a change that improves one evaluation dimension and makes another worse. Which measure would you check before release? Give a threshold and say which result would block deployment.

**Task B:** A team wants to assess whether an agent’s written explanation follows from the evidence it cites. In 2–3 sentences, explain why matching one sample answer word for word would miss good explanations. How would you evaluate them and check the judge’s scores?

---

## Chapter 3 Reading Guide
### Observability

**Assigned Reading:** [LangSmith Observability Quickstart](https://docs.langchain.com/langsmith/observability-quickstart)
**Estimated time:** 30 minutes

---

#### What to Focus On

**Classical Signals + Agent-Specific Signals**

Distinguish a timestamped event (log), a numerical measure (metric), and linked steps for one request (trace). For agents, look for recorded prompts, model responses, tool calls, inter-agent messages, token usage, and retrieval results.

**LangSmith vs. Langfuse**

The lab uses LangSmith’s LangGraph integration. Langfuse supports self-hosting; LangSmith has an enterprise self-hosted option. Check a representative run to see which fields your integration captures.

**OpenTelemetry (OTel)**

OpenTelemetry can send recorded steps to compatible backends. When changing backends, check a sample trace for the request, its child steps and durations, and the model fields you need.

**What to Monitor**

Six signals that indicate production problems:
1. Error rate spike
2. Token cost anomaly (often runaway loops or unbounded context)
3. Retrieval quality degradation
4. Safety/guardrail violations
5. Tool call failure rate
6. Latency above target

**The assigned reading** shows how to set up LangSmith tracing. Open the setup run tagged `verification-run` and identify the overall request and a recorded step inside it. For the Observability Report, use the ten lab runs tagged `module5-lab`.

---

#### Active Reading Tasks

**Task A:** Classify each of the following as a log, metric, or trace: (1) the sequence of tool calls during one user query, (2) average tokens per request over 24 hours, (3) a timestamped record that the agent called `web_search` with a specific query.

**Task B:** Your agent uses five times as many tokens as usual. The code has not changed. Name the monitoring signal and two possible causes from the chapter.

---

## Chapter 4 Reading Guide
### Security Risks for LLM Applications

**Assigned Video:** [OWASP's Top 10 Ways to Attack LLMs: AI Vulnerabilities Exposed](https://www.youtube.com/watch?v=gUNXZMcd2jU) (IBM Technologies)
**Estimated time:** 30 minutes (chapter) + 20 minutes (video)

---

#### What to Focus On

**OWASP Top 10 for LLM Applications (2026)**

OWASP lists ten major risks for LLM applications. For each risk, learn its name, explain it in plain language, and identify one way it could affect an agent.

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

**The Assigned Video** covers the LLM Top 10 from a 2025 perspective. Use the video for examples. Match each name to the 2026 table in the lesson before using its number.

---

#### Active Reading Tasks

**Task A:** Pick an agent system you built or proposed in this course. Identify the three LLM Top 10 risks most relevant to it and explain why in one sentence each.

**Task B:** For each of the following scenarios, identify which Agentic Top 10 entry applies:

1. An attacker poisons a shared memory store so a downstream agent makes biased decisions.

2. Agent A sends a forged message to Agent B, and Agent B acts on it without verifying the source.

3. A malicious MCP server is loaded at runtime.

**Task C:** For the three risks you picked in Task A, write one mitigation each that does not rely on the model behaving well. Use these as starting points for the capstone. You can choose risks from either list there. Explain how each safeguard addresses the risk you selected.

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

Follow the claims-processing agent through the four functions. Notice how the team identifies risks, measures them, chooses safeguards, and assigns responsibility.

**EU AI Act: Four-Tier Classification**

Know the four tiers (Unacceptable, High Risk, Limited Risk, Minimal Risk), what compliance obligations each carries, and one agent example per tier. Key points:
- Classification depends on deployment context, not architecture
- The same agent could be minimal or high risk depending on what decisions it informs
- Check the infringement and the applicable ceiling before citing a penalty. The chapter explains the €15 million and 3% ceilings and the rule for small and medium-sized enterprises. [Article 99](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99)
- Other jurisdictions are drafting similar frameworks, so this matters globally

**Classifying Your Agent**

Use the four chapter questions to describe the use. Then check a listed criterion, including the conditions for any exception. A person reviewing the output is one fact to consider when checking its influence on a decision.

**Human-in-the-Loop (HITL)**

Use NIST to identify who is responsible. For high-risk systems covered by the Act, consult Article 14 on human oversight. Decide which action needs review, what the reviewer sees, and what happens if the reviewer rejects it.

**Governance Artifacts**

Four documentation types: model cards, system cards, risk registers, and incident response plans. Know what each documents and why they exist (demonstrating accountability).

**The Assigned Video** covers the EU AI Act's four tiers and practical compliance obligations for developers.

---

#### Active Reading Tasks

**Task A:** Use the four questions to describe an agent you built or proposed. In two or three sentences, name the decision it informs, identify the relevant criterion in the Act, and explain how the facts fit. If an important fact is missing, name it.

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

Agent B and a reporting dashboard both read Agent A’s JSON summaries. The pipeline team knows about Agent B only. After a format change, the team updates Agent B and its integration tests pass. The dashboard breaks. Which debt category best explains why the tests missed the failure?

**A.** Entanglement. The tests cover components individually and miss their interactions.

**B.** Configuration debt. The tests overlook a setting that differs between environments.

**C.** Unstable data dependencies. A source changed before the system generated the summaries.

**D.** Undeclared consumers. The tests cover the known pipeline and omit the dashboard.

---

**Question 1.2**

One agent saves an inaccurate summary to a shared knowledge base. A second agent cites it in a new summary and saves that too. Later searches find both versions. Which debt category explains why the error grows across runs?

**A.** Feedback loops. Generated summaries re-enter the knowledge base and influence later summaries.

**B.** Unstable data dependencies. A change outside the agents alters what a search returns.

**C.** Entanglement. A change to one component has an unexpected effect on another.

**D.** Configuration debt. Different versions of a search setting retrieve conflicting results.

---

**Question 1.3**

A service runs in one Docker container. Each instance can handle a request on its own. At launch, traffic reaches 20 times its usual level, and the team repeatedly restarts crashed instances by hand. Which pair of functions addresses these problems?

**A.** Container packaging to reproduce the environment, and orchestration to restart failed instances.

**B.** Autoscaling to add instances, and orchestration to detect and restart failed instances.

**C.** Autoscaling to add instances, and a gateway to route requests to the service.

**D.** Rate limiting to control incoming traffic, and secrets management to restore access.

---

**Question 1.4**

A reporting tool breaks after an undocumented output change. Re-indexing a vector store worsens retrieval. A prompt change breaks another agent’s parser. The team proposes one end-to-end test. Which response addresses all three causes?

**A.** Add one representative result to the test for each problem and compare total pass rates.

**B.** Version the model, prompts, and dependencies together and repeat the original test on each release.

**C.** Track output consumers, test retrieval after index changes, and validate the format at the handoff.

**D.** Test the reporting dashboard, retrieval index, and parser separately against their existing local examples.

---

**Question 1.5**

A team is designing a new agent service and debating whether to store API keys in environment variables within their Docker containers or use a dedicated secrets management service (like Vault or AWS Secrets Manager). The environment variables approach is simpler and works in development. What is the strongest argument for the dedicated service in production?

**A.** Manage access, rotation, and audit records for model and tool credentials in one place.

**B.** Use a secrets manager to shorten the time spent on model inference.

**C.** Use a secrets manager so the container can receive values through environment variables.

**D.** Store one shared production key so every service receives the same permissions.

---

## Chapter 2 Quiz
### Evaluating AI Agents

---

**Question 2.1**

Switching to a larger model raises accuracy from 89% to 96%. Time per query rises from 1.2 to 4.8 seconds, and cost rises from $0.05 to $0.38. What evidence would help decide whether to adopt it?

**A.** Whether the prompt and application code stayed the same when the model changed.

**B.** Whether the new accuracy exceeds the highest published benchmark for a different application.

**C.** Whether avoiding more errors is worth the higher cost and delay for these users.

**D.** Whether an automated judge consistently prefers the longer answers from the larger model.

---

**Question 2.2**

An evaluation includes a numeric field with one known correct value and a written justification with several acceptable wordings. Which plan best fits the two outputs?

**A.** Use the known number as the reference and grade both outputs by exact text matching.

**B.** Check the numeric value directly. Score the justification with a rubric and validate the judge on human-scored examples.

**C.** Have people score both outputs from scratch each time the evaluation is run.

**D.** Use a judge model to score both and accept the scores when the two grades agree.

---

**Question 2.3**

A developer edits the agent’s prompt while leaving the application code unchanged. What could happen if the edit reaches users without evaluation?

**A.** A review of the prompt’s wording would supply the same evidence as running the changed agent.

**B.** The instructions could change the agent’s behavior even though the application code still passes its tests.

**C.** The effect could be measured later by grouping prompt changes in quarterly reviews.

**D.** Existing code tests would catch any change in behavior because the model version stayed fixed.

---

**Question 2.4**

Spanish-language support tickets wait longer than English-language tickets of equal urgency because the agent sends them to a lower-priority queue. Which evaluation dimension most directly measures that difference in service?

**A.** Fairness and bias, by comparing service across language groups at the same urgency.

**B.** Safety and alignment, by checking whether responses stay within permitted bounds.

**C.** Robustness, by measuring performance on an unfamiliar input type.

**D.** Task accuracy, by checking the overall share of tickets sent to the right queue.

---

**Question 2.5**

A release gate blocks an update when robustness falls from 91% to 74% on adversarial inputs. Accuracy on standard inputs rises from 91% to 95%. The manager thinks adversarial inputs will be rare. Under the team’s stated gate, what should happen?

**A.** Release with extra monitoring so the team can respond if an adversarial input arrives.

**B.** Release on the strength of the higher standard accuracy and collect robustness data afterward.

**C.** Replace the robustness test with a judge whose score can be averaged with standard accuracy.

**D.** Hold the release and investigate the failed robustness check before deciding how to proceed.

---

## Chapter 3 Quiz
### Observability

---

**Question 3.1**

A team reviews their agent's observability data and finds three items: (1) the average token count per request has increased 40% over the past week, (2) a timestamped record showing the agent called `web_search("latest earnings report")` at 14:32:07, and (3) the full sequence of steps — prompt construction, two tool calls, and a final response — for a single user query that took 12 seconds. Classify each as a log, metric, or trace.

**A.** (1) log, (2) trace, (3) metric

**B.** (1) trace, (2) metric, (3) log

**C.** (1) metric, (2) log, (3) trace

**D.** (1) metric, (2) trace, (3) log

---

**Question 3.2**

Average response time rises from 2 to 9 seconds. Error rate, throughput, and CPU usage look normal. Which comparison would show whether the agent is doing more work per request?

**A.** Compare gateway rate limits and overall queue length between the two periods.

**B.** Compare CPU and memory for the busiest containers during the same interval.

**C.** Compare slow and typical traces for prompt tokens, tool-call counts, and time per call.

**D.** Compare error rates by tool and look for an increase in failed requests.

---

**Question 3.3**

A team needs fast tracing setup for its LangGraph agent. A future audit may require self-hosting. Which plan meets today’s lab needs and tests whether the trace data will travel?

**A.** Start with LangSmith and check a representative OpenTelemetry export in a compatible backend.

**B.** Choose OpenTelemetry alone as the service for storing traces and managing access.

**C.** Choose a self-hosted service and assume that it captures every field used in the lab.

**D.** Keep the hosted service and use a successful trace as proof of future audit compliance.

---

**Question 3.4**

Over two weeks, users say that a RAG agent’s answers have become generic. Error rate, latency, and token use look stable. Which signal would you inspect first to test whether retrieval is contributing?

**A.** Compare daily token totals with the budget for the new version.

**B.** Compare retrieved passages and relevance scores for the same questions before and after the decline.

**C.** Compare refusal rates on the affected questions with the safety threshold.

**D.** Compare the slowest response times with the service’s timeout limit.

---

**Question 3.5**

A user reports a wrong answer. The dashboard shows a successful request, typical latency (2.1 seconds), and typical token usage (1,800). What do these establish, and where would you look next?

**A.** They establish that retrieval succeeded. Compare the final answer length with typical answer lengths.

**B.** They establish that the model behaved as expected. Compare the user’s reaction with earlier ratings.

**C.** They show that the judging rubric failed. Replace the outcome score with an automated judge score.

**D.** They show an ordinary completion. Inspect the recorded inputs, passages, tool results, and model response.

---

## Chapter 4 Quiz
### Security Risks for LLM Applications

---

**Question 4.1**

During a review of a research agent, the team finds that altered documents rank ahead of relevant sources in vector search. The model follows its assigned instructions, and its training data is unchanged. Which risk best describes what happened?

**A.** ASI06 Memory & Context Poisoning. A false fact persists in the agent’s stored history.

**B.** LLM01 Prompt Injection. Retrieved text instructs the model to change its behavior.

**C.** LLM05 Data and Model Poisoning. Altered training examples change the model itself.

**D.** LLM09 Vector and Embedding Weaknesses. The ranking changes which evidence the model receives.

---

**Question 4.2**

A support agent follows misleading instructions in a user message. Its database tool returns another customer’s records. Which risk changed what the agent did, and which permission problem let it retrieve the records?

**A.** LLM03 Excessive Agency and LLM10 Improper Output Handling.

**B.** LLM02 Sensitive Information Disclosure and LLM06 Unbounded Consumption.

**C.** LLM01 Prompt Injection and LLM07 Misinformation.

**D.** LLM01 Prompt Injection and LLM03 Excessive Agency.

---

**Question 4.3**

During an outage, a tool returns incorrect financial figures to Agent A. Agent B uses them to calculate a growth rate. Agent C includes the rate in a client report. Which risk explains how the wrong figures reached the report?

**A.** ASI02 Tool Misuse & Exploitation. An agent selects a tool for an unauthorized task.

**B.** ASI08 Cascading Failures. An unchecked upstream error carries into each later step.

**C.** ASI10 Rogue Agents. Agents pursue work outside their assigned roles.

**D.** ASI01 Agent Goal Hijack. A change in the agents’ objective alters their work.

---

**Question 4.4**

An employee trusts an agent that summarizes compliance documents. A message sent through a compromised account appears to carry the agent’s recommendation. The employee relies on it and skips vendor review. Which risk best explains that decision?

**A.** ASI09 Human-Agent Trust Exploitation. The recommendation’s apparent authority displaces the employee’s usual checks.

**B.** ASI01 Agent Goal Hijack. An agent is redirected to a different task.

**C.** ASI03 Identity & Privilege Abuse. A compromised account gives its holder another identity.

**D.** ASI07 Insecure Inter-Agent Communication. One agent accepts an unverified handoff from another.

---

**Question 4.5**

A review finds two failures. A chatbot discloses its hidden system instructions. An agent then uses a connected tool for an unauthorized action. Which pair of risks best explains what happened, in order?

**A.** ASI01 Agent Goal Hijack followed by ASI02 Tool Misuse & Exploitation.

**B.** LLM01 Prompt Injection followed by LLM02 Sensitive Information Disclosure.

**C.** LLM08 Hidden Context Exposure followed by ASI02 Tool Misuse & Exploitation.

**D.** LLM02 Sensitive Information Disclosure followed by ASI04 Agentic Supply Chain Vulnerabilities.

---

## Chapter 5 Quiz
### Responsible AI: Governance, Compliance, and Accountability

---

**Question 5.1**

An EU company uses an agent to summarize vendor contracts for its lawyers. They check the documents themselves. An EU life insurer uses the same software to assess individual applicants’ risk and recommend premiums. Underwriters use those recommendations when setting prices. Under the EU AI Act, how do the two uses compare?

**A.** Both are High Risk because each team uses the agent to process commercially sensitive documents.

**B.** Both are Limited Risk because a professional reviews the output before deciding what to do.

**C.** The first is Limited Risk and the second is Unacceptable Risk because premiums affect people financially.

**D.** Minimal Risk for contract summaries and High Risk for pricing an individual life insurance policy.

---

**Question 5.2**

A team deploys a claims-processing agent. Post-deployment monitoring reveals that denial rates for one zip code are 3x higher than the national average. They implement a confidence threshold that routes low-confidence denials to a human reviewer. Six months later, they audit the threshold and discover it reduced the disparity but introduced processing delays that disproportionately affected the same zip code. Which NIST RMF functions does this scenario primarily illustrate, and what does the six-month audit reveal about the framework?

**A.** Govern → Manage. Assigning responsibilities established who could intervene in denials.

**B.** Map → Manage. The team first described where the agent would operate, then introduced a safeguard.

**C.** Manage → Govern. Applying a safeguard established the policy for who controls the system.

**D.** Measure → Manage. Monitoring identified a disparity in denials, and the team changed its routing rule.

---

**Question 5.3**

A hiring agent rejects every résumé containing non-English text because its model handles those inputs poorly. The team needs to (1) document this model limitation, (2) notify affected applicants and engineers, and (3) track the risk of future incorrect rejections, its impact, and the mitigation. Which artifacts serve those three purposes, in order?

**A.** Model card; risk register; incident response plan

**B.** Model card; incident response plan; risk register

**C.** System card; incident response plan; risk register

**D.** Risk register; system card; model card

---

**Question 5.4**

A claims-processing agent drafts denial letters and routes them to a human reviewer for approval. The reviewer sees the draft letter, a summary of the claim, and the agent's final recommendation. What critical information is missing from this review workflow?

**A.** The draft and its summary, because consistency between them confirms the decision.

**B.** A confidence score for the draft, without the records used to produce it.

**C.** The cited claim records, the policy criteria applied, and any missing or conflicting evidence.

**D.** A complete activity log from every agent, regardless of whether its steps influenced this claim.

---

**Question 5.5**

A team builds an agent that generates weekly summaries of internal engineering metrics (build times, test coverage, deploy frequency) for their own engineering managers. No external users are affected and no individual performance data is included. A product manager proposes redeploying the same agent to generate performance summaries used in annual employee reviews. Using the four classification questions, what changes?

**A.** The use now evaluates individual workers. Check Annex III’s employment criteria and how the summaries influence reviews.

**B.** Transparency becomes the only issue because the summaries are shown to employees’ managers.

**C.** The use stays minimal risk because a manager reads the summaries before making a final decision.

**D.** The classification stays the same because the software and its technical architecture are unchanged.

---

Created: 08/13/2026 (C. Lizárraga)
Updated: 10/26/2026 (M. Yung)
