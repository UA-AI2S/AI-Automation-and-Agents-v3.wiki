## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

**Time:** 8 hours

<!-- <p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/ResponsibleAgenticAIControl.png" width=900> -->

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/AI_Agents_Technical_Debt_Comparison.png" width="900" alt="Five production risks and their remedies, described below">

<details>
<summary>Read the examples in the diagram</summary>

| Hidden technical debt | What could go wrong | What to check or change |
|---|---|---|
| Component entanglement | A prompt change breaks the parser that reads the answer. | Agree on an output format and validate it at the handoff. |
| Unstable data dependencies | Rebuilding the search index quietly changes which passages the agent finds. | Run familiar questions against the new index and check the passages before release. |
| Feedback loops | An agent saves a mistaken answer in shared memory and keeps drawing on it. | Track where saved content came from and check it before reusing it. |
| Configuration debt | Prompt, model, and temperature settings are scattered across files. | Keep a versioned configuration and review changes. |
| Undeclared downstream consumers | Another team’s dashboard relies on an output field that disappears. | Document and version the output format, and track who uses it. |

The figure also shows five infrastructure layers. Containers package the application and its dependencies. An orchestrator monitors and restarts instances. A gateway handles incoming requests, authentication, encrypted connections, and rate limits. A secrets manager stores credentials outside the application image. Autoscaling adjusts the number of running instances as demand changes.

</details>


***

<p><b>Presentation slides:</b> <a href="https://docs.google.com/presentation/d/1c_35wWwBOuPe8UNgX1xHRQQtzN7k5AIqz3APMWy2Xgk/edit?usp=sharing"><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Module5_Intro.png" width="600" alt=""><br>Open the Module 5 presentation slides</a></p>

***



## a. Introduction

The agents you built in this course ran in a notebook. Module 5 introduces what is needed to bring an agent to production, focusing on evaluation and responsible AI practices. This is not an all-inclusive guide, but it covers the key areas you need to be aware of.

This module introduces five areas:

- **Production readiness:** Recognize the hidden technical debt in agent systems and the infrastructure layers that serving real users requires.
- **Evaluation:** Evaluate a change across six dimensions: task accuracy, safety and alignment, resource efficiency, robustness, fairness and bias, and observability.
- **Observability:** Turn on LangSmith tracing and open one run. Follow the tool calls, see where the agent spent time, and look for the first step that went wrong.
- **Security:** Identify and mitigate the OWASP Top 10 risks for LLM applications and for agentic applications, using the agent architectures you already built as concrete examples.
- **Governance:** Examine how the EU AI Act applies to an agent’s intended use. Use the voluntary NIST AI Risk Management Framework to identify risks, plan safeguards, and assign oversight.

You will instrument a research agent with LangSmith, run a controlled experiment comparing configurations, and complete the course capstone: a discussion where you revisit your agent system design and add the security, oversight, monitoring, and evaluation plan it would need for responsible deployment.


***

## b. Topics Covered

* From prototype to production: hidden technical debt and the production infrastructure stack
* Multi-dimensional agent evaluation: the six dimensions, LLM-as-judge, and automated checks that can block a release when performance drops (CI/CD quality gates)
* Agent observability: traces, agent-specific signals, and instrumentation with LangSmith
* Security risks for LLM applications: the OWASP Top 10, prompt injection, excessive agency, and vector store attacks
* Responsible AI governance: EU AI Act risk tiers, NIST AI RMF, governance artifacts, and human-in-the-loop

***

## c. Learning Objectives

* **Explain** what changes between a prototype agent and a production deployment, and what each infrastructure layer solves (LO 1)
* **Evaluate** an agent across the six evaluation dimensions, using automated tests and LLM-as-judge where appropriate, and identify where automated metrics fall short (LO 2)
* **Instrument** a LangGraph agent with LangSmith tracing and analyze latency, token, and error data from real traces (LO 3)
* **Identify** OWASP Top 10 risks (LLM and Agentic) in an agent system and specify layered mitigations for the highest-priority risks (LO 4)
* **Classify** an agent system under the EU AI Act tiers, and specify NIST AI RMF mitigations, oversight checkpoints, and the governance artifacts needed to document them (LO 5)

## d. Module 5 Checklist

| Chapter | Type | Primary LOs | Deliverable |
| :--: | :-- | :-- | :-- |
| **1** | From Prototype to Production — What Changes and Why | LO 1 | Chapter 1 Quiz |
| **2** | Evaluating AI Agents — Beyond "Does It Work?" | LO 2 | Chapter 2 Quiz |
| **3** | Observability — Seeing Inside Your Running Agent | LO 3 | Chapter 3 Quiz |
| **4** | Security Risks for LLM Applications — The OWASP Top 10 | LO 4 | Chapter 4 Quiz |
| **5** | Responsible AI — Governance, Compliance, and Accountability | LO 5 | Chapter 5 Quiz |
| **Lab** | Guided Lab Exercise | LO 3 | Checkpoint in your notebook: confirm ten LangSmith traces and complete the Observability Report |
| **Project** | Hands-On Project | LO 2, 3 | Compare configurations across three evaluation dimensions. Submit the combined lab and project notebook once in the Module 5 LMS assignment. |
| **Discussion** | **Course Capstone:** Responsible Deployment Plan for your own agent system | LO 1–5 | Discussion Post + Peer Reply |


## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| Chapter Quizzes (Units 1–5): 100% of module grade — 20% each |
| Capstone Discussion Post + Peer Reply: required for certificate — completion only, but this is where the whole course comes together, so give it and your classmates' posts real attention |

***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 10/121/2026 (M. Yung)
