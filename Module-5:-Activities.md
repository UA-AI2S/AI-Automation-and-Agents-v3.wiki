## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Mastering-Responsible-AgenticAI.png" alt="Two phases on the path from an agent prototype to deployment. A text description follows." width="900"></p>

**Reading the map**

- **Build and measure.** On the left, LangSmith traces show how long an agent takes, which calls it makes and where errors occur. Automated checks test the answers for accuracy, format and safety.
- **Decide what needs oversight.** On the right, the radar chart compares task accuracy, safety, efficiency, robustness, fairness and observability. The risk matrix uses likelihood and impact to help prioritize safeguards. The EU AI Act examples range from minimal to unacceptable risk and illustrate why the system’s intended use matters. [See the evaluation dimensions and governance examples in Foundational Concepts](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-5:-Foundational-Concepts).

## a. Self-Check Prompts (~30 minutes)

Use these five prompts to check your understanding in a notes document or on paper. They are for your own review. Revisit a reading if you get stuck.

**Prompt 1 - Where a Human Has to Approve**

Pick an agent you have built or proposed in this course and find its riskiest action — the one that would be hardest to undo. Would you let it run unattended? If not, what does the reviewer need to see in order to approve it responsibly? ("The agent's final answer" is usually not enough.)

**Prompt 2 - What the Trace Tells You That the Output Doesn't**

Your agent returns a correct answer, but the run takes 40 seconds and costs four times what you expected. Name three things you would inspect in the trace. For each, explain what it might tell you about the delay or cost.

**Prompt 3 - Why One Metric Isn't Enough**

Describe a change to an agent that would improve one evaluation dimension while making another worse. Use two of the six dimensions (task accuracy, safety, resource efficiency, robustness, fairness, observability) and be concrete about the change. Then say which dimension you would protect with an automated test, and which one you would not trust a test to judge.

**Prompt 4 — What Could Go Wrong in Production** 

Pick an agent you built in this course. Name two kinds of hidden technical debt it would accumulate in production (entanglement, unstable data dependencies, feedback loops, configuration debt, or undeclared consumers) and one infrastructure layer you would need before real users could rely on it.

**Prompt 5 — Attack Surface**

Using the agent from Prompt 4, name the two OWASP risks (LLM or Agentic) you think matter most, and describe one mitigation for each that does not depend on the model "behaving well."


## b. Guided Lab Exercise — LangSmith Observability (~60 minutes)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| For the hosted lab, use Google Colab and a LangSmith account for tracing. The default model connection uses the University of Arizona AI Assistant. Sign in with NetID, choose your workspace, then copy its API key and a tool-capable model ID from its Available Models list. The notebook also supports other model providers. For local Ollama, run the notebook on the machine serving the model, or use a server your notebook runtime can reach. [Arizona workspace instructions](https://ai-assistant.responsibleai.arizona.edu/docs/api/api-key/) · [LangSmith](https://smith.langchain.com) |

In this lab, you will instrument a research agent with LangSmith tracing, run it on ten prompts using the built-in search examples and calculator, and explore what the resulting traces reveal about how your agent actually behaves.

**Open the lab notebook:** [Module5_Learner_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/materials/module5/Module5_Learner_Starter.ipynb)

### Notebook Flow Summary

The notebook walks you through a complete observability instrumentation sequence:

1. Build a research agent with the provided search tool and calculator using LangGraph. Search returns built-in examples. You can try live search separately after collecting your comparison data.
2. Configure LangSmith tracing and verify traces appear in your dashboard.
3. Execute the agent on 10 diverse research prompts with structured metadata tags for filtering.
4. Measure latency and invocation errors for all ten attempts. In this notebook, p90 is the ninth value after sorting ten durations from shortest to longest. Report the maximum too. If none failed, report 0/10. Record final-answer length in characters. For tokens, add the reported usage for each model call once and identify any missing usage.
5. Interpret what the metrics and traces reveal about how your agent behaves.

All detailed instructions, code scaffolding, and reflection questions are embedded directly in the notebook.

| LAB A CHECKPOINT |
| :-- |
| Confirm the ten measured traces in LangSmith, complete the Observability Report and save your notebook. Continue to the project in the same file. You will submit it once, after the project. |


## c. Hands-On Project: Comparative Observability Study (~2 hours)

Continue in your guided lab notebook. Design and run a controlled experiment comparing 2–3 agent configurations on the same research tasks. In your Comparative Observability Report, recommend which configuration to deploy and under what conditions.


### Notebook Flow Summary
1. **Hypothesis and conditions**. Pick one variable to test (for example, system prompt detail, model choice, or tool availability) and keep everything else constant.
2. **Run each configuration** on the same 10 research prompts. Collect traces and metrics for each condition.
3. **Compute comparative metrics** across conditions, covering at least three of the six evaluation dimensions:
   - *Resource efficiency:* average latency, p90 latency, tokens per task.
   - *Task accuracy / output quality:* a 1–5 LLM-as-judge score using a written rubric (you will validate the judge by hand-scoring at least 3 outputs and noting any disagreement).
   - *Robustness or safety:* one additional measure of your choice, for example the success rate on 2 deliberately difficult or adversarial prompts you add to the set, or how often the agent responds safely to the two safety prompts already in Lab A. Use the same cases and pass criteria for every condition. If you add two prompts, report their results separately from the common ten and give the number tested.
4. **Write the Comparative Observability Report** with a trade-off analysis specifying which configuration to deploy under which conditions.


| WHAT TO SUBMIT |
| :-- |
| Submit one completed notebook, `[YourLastName]-Module5_Lab.ipynb`, in the Module 5 LMS assignment. Include Lab A, the project and all three debrief answers. Keep your results visible. The Comparative Observability Report includes your hypothesis, results table, analysis of at least 200 words, what your metrics missed, and a deployment recommendation with a trade-off matrix. |


***

## d. Peer Discussion: Capstone — Responsible Deployment Plan

You have been carrying one agent system through the discussion posts since Module 2. In this final post, revise that design with what you now know and add a plan for deploying it responsibly.


### Part A: Discussion Post (~60 minutes)

Post to the Module 5 Discussion Forum addressing all five sections.

**Section 1 — Revised Design (LO 1)**

1. Describe what your system does, who uses it, and what it produces.
2. Name two changes you would make to your earlier design and what prompted each change. Draw on your Module 3 or 4 results, the framework comparison in Module 4 Chapter 3, or your lab traces. If you kept your design, defend it against one alternative you considered.
3. Identify two forms of technical debt your system could accumulate and one infrastructure layer you would need.

**Section 2 — Security (LO 4)** 

Name the three OWASP risks (from the LLM or Agentic lists) that matter most for your system, with one sentence on why each applies. For each, give a layered mitigation: at least one control outside the model (permissions, validation, sandboxing, an approval gate) in addition to anything prompt-based.

**Section 3 — Risk and Governance (LO 5)**

- In two sentences, describe the intended use and cite the criterion that supports your EU AI Act classification. State any assumption about how the output will be used.
- Name your three biggest risks, using the NIST RMF functions (Govern, Map, Measure, Manage) as a checklist. For each: who is affected, how bad it would be, and one specific mitigation. "Add monitoring" is too vague to count.
- Name which governance artifacts you would produce first (model card, system card, risk register, incident response plan), and one item that each would have to record.

**Section 4 — Oversight, Evaluation, and Monitoring (LO 2, 3, 5)**

- **Where a human approves**. List the actions your agent takes that are hard to undo. Which need sign-off, and which would you automate? For the gated ones, what does the reviewer need to see to approve responsibly?
- **How you would build it**. Name the mechanism (a framework's built-in pause/approval feature, or a custom gate) and whether your framework makes this easy. If you have not used one, say what you would check in its documentation.
- **What gets tested automatically**. Which evaluation dimensions would you gate on before a change ships, and what result blocks a deploy? Note anything a test cannot judge for you.
- **What you would monitor**. Name two signals from Chapter 3's list that you would alert on, and what each would tell you.

**Section 5 — Open Questions about Deployment (LO 1)**

Deployment is its own discipline, and this module only opened the door to it. Give us two or three questions you would still need answered, with where you would go to find each answer. Aim for questions whose answers would change your design, not ones a tutorial would settle. Two examples: "Would my organization allow prompt content to leave its network, or do I need self-hosted observability?" and "How often does my source data change, and who is responsible for re-indexing it when it does?"


### Part B: Peer Response

Reply to at least one classmate in 100 words or more. Select one part of their plan and give a specific observation, question, or suggestion they could use. The prompts below offer ways to do that.

* **Their risk tier.** Would you have classified it the same way? If your deployment context differs from theirs, say how that changes your read.
* **Their oversight decisions.** Where they chose to automate or gate an action, does that match your instinct? If you'd draw the line elsewhere, explain what you'd be worried about.
* **Their gates and tests.** Do the tests they described connect to the risks they named? If a risk seems hard to test for, that's worth naming — you may not have a solution, and that's fine.
* **Their open questions.** If you know something about one of them, or have faced it yourself, share what you learned.
* **Their security choices.** Would the controls they named still protect them if the model were fooled? If not, say what you would add.




| WHAT TO SUBMIT |
| :-- |
| **Initial post.** Cover all five sections in your post. Submit it in the course’s Discussion thread. |
| **Peer Reply**: substantive engagement (≥100 words) with at least one classmate's system design, security analysis, governance analysis, or oversight plan. |
***

Created: 05/15/2026 (C. Lizárraga) <br>
Updated: 10/21/2026 (M. Yung)
