<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Multi-Agent-Orchestration-Map.png" width="900" alt="Module 4 roadmap, described below">

Follow one report from the Researcher to the Analyst to the Critic. The Critic can return a draft to the Analyst for up to two revisions. If a handoff fails, use the execution log to see what each role received and returned.

The project asks you to make two comparisons. First, compare how you built the three-role team in LangGraph and CrewAI. Then compare the LangGraph team with a single agent on the same task and model. Passing drafts and feedback between agents can take extra time and tokens. This is *coordination overhead*. Does the team’s result justify its time and token cost?


## a. Self-Check Prompts (~30 minutes)

Answer the three prompts in your notes or on paper. They are for practice and carry no grade. If you get stuck, revisit the relevant reading.

**Prompt 1 - When Not to Use Multi-Agent Architecture**

Describe one concrete scenario where a single ReAct agent would be a better choice than a multi-agent pipeline. What characteristic of that task makes it unsuitable for multi-agent decomposition?

**Prompt 2 - Coordination Architectures**

Compare two of the four coordination architectures, hierarchical supervisor-worker and role-based sequential pipeline. For each, identify a workflow from your own domain that would naturally fit and explain why in two to three sentences.

**Prompt 3 - Coordination Failure Diagnosis**

A three-agent pipeline (Researcher → Analyst → Critic) keeps running. The Critic rejects the Analyst’s drafts and sends them back. Which change to routing or state would prevent the run from continuing indefinitely? What would you look for in the log to explain why the drafts keep coming back?

***

## b. Lab Exercise (~2 hrs)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| Open the notebook in Google Colab with a Google account. Choose one model provider in the notebook: Hugging Face inference providers, OpenAI, Groq, or Ollama. Enter any required key at the masked prompt. Model-provider charges and usage allowances are separate from Colab access. For Ollama on your own computer, run the notebook there or use a server your Colab runtime can reach. |

In this lab, you will specify, implement, and run a three-role sequential pipeline (Researcher → Analyst → Critic) in LangGraph. The pipeline uses a typed state schema, a deterministic quality gate, and critic-triggered revision cycles capped at two iterations. This is the Role-Based Sequential Pipeline pattern from Chapter 2, extended with a bounded feedback loop.

**Open the lab notebook:** [Module4_Learner_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/materials/module4/Module4_Learner_Starter.ipynb)

### Notebook Flow Summary

The notebook walks you through a complete multi-agent pipeline build sequence in two phases:

* **Phase 1: Role specification.** Before writing code, describe each of the three roles. Give its name and responsibility, input format, output format, handoff condition, and one likely failure with a structural mitigation.
* **Phase 2:** LangGraph implementation. Define the state schema, implement the nodes with structured logging, wire conditional routing with a hard revision limit, and run the pipeline on a complex topic of your choice.


All detailed instructions, checks, and logging prompts are embedded directly in the notebook.

| WHAT TO SUBMIT |
| :-- |
| Submit the completed lab notebook through the course assignment. Complete sections 1–2, run the lab cells, and leave the outputs visible. Answer all three debrief questions in at least two sentences each. Filename: `Module4_Lab_[YourName].ipynb`. |


## c. Hands-On Project: Framework Comparison (~2 hours)

In this project, you will continue in the same notebook from the guided lab to implement an equivalent three-role pipeline in CrewAI and write an evidence-based comparison between the two frameworks.

### Notebook Flow Summary

The notebook walks you through a controlled framework comparison:

1. **CrewAI implementation.** Build the same Researcher → Analyst → Critic pipeline with CrewAI's Agent, Task, and Crew abstractions, using the same topic, model, and quality criteria as the LangGraph version.
2. **Framework comparison report.** Write at least 200 words comparing implementation verbosity (measured lines of code), observability, customization flexibility, and developer experience. Use the evidence table in section 4 of the starter to organize what you observed in each framework.
3. **Single-agent baseline.** Run one ReAct agent on the same topic and model. Record the results for the LangGraph pipeline and the single-agent run in a table:


| Measure | LangGraph pipeline | Single agent |
| :-- | :-- | :-- |
| Task accuracy (1–5 rubric below) |   |   |
| Total tokens |   |   |
| Wall-clock latency (s) |   |   |

Compare the totals. Pipeline tokens above baseline (%) = 100 × (pipeline tokens − single-agent tokens) ÷ single-agent tokens.

Score accuracy with this rubric: 1 = incorrect or hallucinated; 2 = partially correct; 3 = correct but incomplete; 4 = complete; 5 = complete, well-structured, and evidence-grounded.

**4. Qualified recommendation.** In 3–5 sentences, state whether the multi-agent pipeline is justified for this task. Cite your metric values, state the conditions under which your conclusion holds, and say what result would change it. A statement that "both approaches have trade-offs" is not a recommendation.

*Note:* with a single run per configuration, state this as a limitation (scores can vary between runs).





| WHAT TO SUBMIT |
| :-- |
| Submit through the course assignment. <br> **Lab:** `Module4_Lab_[YourName].ipynb` (sections 1–2). <br> **Project:** `Module4_Project_[YourName].ipynb` (sections 1–4: Lab sections plus CrewAI, comparison, and baseline). Both frameworks must use the same topic and model. |



***

## d. Peer Discussion

### Part A: Discussion Post (~30 minutes)

For this discussion post, identify a complex workflow from your domain that you think would translate well to a multi-agent system. Choose one that you understand deeply enough to analyze its structure. Your post should include the following:

* **Workflow description:** Briefly describe the workflow and why it is a good candidate for a multi-agent system.
* **Coordination architecture:** Name your coordination pattern. In two sentences, explain how the work divides into tasks and which tasks depend on another task’s output. Use those details to show why the pattern fits.
* **Agent roles:** List each agent role with a one-sentence responsibility, what it receives as input, and what it passes as output.
* **Failure modes:** Identify at least two coordination failure modes specific to your workflow, named using the MAST taxonomy. For each, describe at least one structural mitigation (a change to routing logic, state schema design, or termination conditions). If you also propose a prompt-level fix, explain why it is not sufficient on its own.


Optional: Feel free to mention anything surprising or unexpected about the multi-agent systems you built in the lab/hands-on.

### Part B: Peer Response

Reply to at least one classmate's post with substantive feedback to their proposal. Consider: does their mitigation strategy actually prevent the failure they described, or does a structural gap remain? Would a different agent division or coordination pattern serve their workflow better, and why?

| DISCUSSION SUBMISSION |
| :-- |
| * Forum post: MAS Architecture Outline. Post directly in LMS Discussion Forum - no file attachment needed for the post itself.|
| * Forum reply: substantive critique of one classmate's outline - failure mode gap or alternative architecture argument. |

***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 10/14/2026 (M. Yung)


