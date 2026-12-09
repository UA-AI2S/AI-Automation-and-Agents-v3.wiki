## Multi-Agent Systems

**Time:** 8 hours

<!-- <p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Building_AIAgents_Two_Paths.png" width=900> -->

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Multi-Agent_Architectural_Decision_Flowchart.png" width="900" alt="Decision flowchart for testing a multi-agent design">

Consider testing a team when the task exceeds one context window, calls for different specialties, has work that can run in parallel, needs an independent quality check, or must handle greater volume. Compare the team with one agent on the same task. Either can be the better choice once you account for answer quality, token cost, and time.

*** 

<p><b>Presentation slides:</b> <a href="https://docs.google.com/presentation/d/1z0ogKUnDOAJaLmcJYqhFfjiYKKbH2-N-RoB2AoTeb78/edit?usp=sharing"><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Module4_Intro.png" width="600" alt=""><br>Open the Module 4 presentation slides</a></p>

***

## a. Introduction

In a multi-agent system (MAS), agents share work much as people do on a team. In a guided Jupyter notebook on Google Colab, you’ll build the same workflow in LangGraph and CrewAI. A Researcher gathers material, an Analyst drafts an answer, and a Critic reviews the draft. In the LangGraph workflow, the Critic can send it back for revision.

Agents can specialize, run independent tasks in parallel, and check one another’s work. Each handoff also takes time, uses tokens, and adds a step you have to maintain. A well-designed single agent can outperform a team that coordinates poorly.

***

## b. Topics Covered

* Multi-agent coordination architectures and selecting among them
* LangGraph implementation of a role-based multi-agent pipeline
* Specifying agent roles and input–output interfaces
* Framework comparison: LangGraph vs. CrewAI (with AutoGen as a conceptual reference)
* Diagnosing coordination failures with the Multi-Agent System Failure Taxonomy (MAST)
* Evaluating multi-agent systems against a single-agent baseline

***

## c. Learning Objectives

* **Classify** the four coordination architectures and their characteristic failure points, and select one for a given task structure (LO 1)
* **Implement** a LangGraph role-based pipeline with a typed state schema, conditional routing, a bounded revision loop, and structured logging (LO 2)
* **Specify** a three-role pipeline with defined responsibilities, input–output interfaces, and handoff conditions (LO 3)
* **Compare** LangGraph and CrewAI on implementation verbosity, observability, customization flexibility, and developer experience (LO 4)
* **Use MAST** to diagnose a coordination failure and recommend a change to the agents’ roles, handoffs, or stopping rules (LO 5)
* **Evaluate** whether a multi-agent architecture is justified relative to a single-agent baseline using task accuracy, token cost, latency, and coordination overhead (LO 6)


## d. Module 4 Checklist

| Chapter | Type | Primary LOs | Deliverable |
| :--: | :-- | :-- | :-- |
| **1** | Why Multi-Agent Systems Exist | LO 1, 6 | Chapter 1 Quiz |
| **2** | The Four Coordination Architecture Patterns | LO 1 | Chapter 2 Quiz |
| **3** | Orchestration Frameworks: LangGraph, AutoGen, and CrewAI | LO 2, 4 | Chapter 3 Quiz |
| **4** | Coordination Failure Taxonomy: The MAST Framework | LO 5 | Chapter 4 Quiz |
| **5** | Evidence-Based Benchmarking | LO 6 | Chapter 5 Quiz |
| **Lab** | Guided Lab Exercise | LO 2, 3 | Colab notebook: three-role pipeline in LangGraph |
| **Project** | Hands-On Project | LO 4,6 | CrewAI implementation, framework comparison, and single-agent baseline |
| **Discussion** | Multi-agent system outline for your domain | LO 1, 3, 5 | Discussion post + peer reply |


## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| The five chapter quizzes make up 60% of the module grade. Each counts for 12%. |
| Guided Lab (submitted notebook): 20% |
| Hands-On Project (submitted notebook): 20% |
| For the certificate, post your outline and reply to at least one classmate. Explain a gap in their proposed safeguard or why a different architecture might fit their workflow better. The discussion counts for completion and carries no grade. |
| Self-check prompts are ungraded practice. |



***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 10/14/2026 (C. Lizárraga)
