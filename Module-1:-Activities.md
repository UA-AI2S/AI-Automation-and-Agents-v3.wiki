<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Automation-Designers-LP.png" width=900>


This Activity Guide contains the hands-on activities for Module 1. 

+ Self-check prompts (~10 min)
+ Lab A: Set up Ollama and run LLM models on your own computer (~45 min)
+ Lab B: Set up OpenWork as your local agent interface (~45 min)
+ Workflow Audit Project (~2.5 hrs)
+ Discussion Post + Reply (~30 min)

### a. Self-Check Prompts (ungraded) (~10 min)

Before moving ahead, write brief answers to the three prompts below in a personal notes document or on paper.

**Prompt 1 - Agent vs. Chatbot**

In your own words, what is the difference between a chatbot and an AI agent? Write one precise sentence that would help a colleague who has not taken this course determine whether a new system is an agent.

**Prompt 2 - Agent Loop Diagram**

Close your notes. Sketch the agent loop from memory. Label each stage and write one sentence describing what happens at that stage. If you cannot reproduce the loop without looking, review the agent-loop diagram in Chapter 1 before proceeding.

**Prompt 3 - Paradigm Placement**

Place the following tools in order from least to most technical user requirement: n8n, LangGraph,
OpenWork, Claude Code, CrewAI. Write your ranking and a one-sentence rationale for why you
placed each tool in its position.


If Prompt 3 reveals uncertainty, re-read the Automation Landscape Overview.

***

## b. Guided Lab Exercise (~2 hrs)

Complete Lab A first, then Lab B. Use one lab log for both. In Lab A you’ll see how a model responds to three prompts. In Lab B you’ll give an agent access to a practice folder and check what it actually creates.

Submit your log in the Module 1 lab assignment in the LMS and keep a copy for your portfolio. This is formative work. Screenshots are optional.

### Lab A - Run models locally with Ollama [~40 minutes]

Use Ollama to run the model on your computer. For each prompt in A2–A4, record the prompt, what the model returned, and your observations in the lab log. Finish with the short reflection.

#### A1.  Install Ollama and Pull the Llama3.2 Model [~20 minutes]

1. Visit [ollama.com](https://ollama.com/) and follow the installation instructions for your operating system (supports macOS, Linux, and Windows.)
2. Open a terminal (macOS: Terminal app; Windows: Command Prompt or PowerShell). Run: `ollama pull llama3.2`
3. This downloads the 3B-parameter Llama 3.2 model (~2.0 GB). Wait for the 'success' confirmation before proceeding.
4. Run `ollama run llama3.2`. When the chat prompt appears in your terminal, enter A2, A3, and A4 there. In this exercise, the chat has no web lookup or file tools attached.

| HINT |
| :-- |
| If the download fails, check the model's current download size and your available disk space. Allow additional space for Ollama and its files. The phi3:mini model is not a smaller alternative to the default llama3.2 model.|

#### A2. Factual Question About AI Agents [~5 minutes]

Submit the following prompt:

> 'What is the ReAct reasoning pattern? Explain how the Thought/Action/Observation cycle works and give one concrete example.'

Observe: How accurate was the response? Verify against your readings and note any errors or unexpected behavior.

#### A3. Multi-Step Reasoning Prompt [~5 minutes]

Submit the following prompt:

> 'Plan the steps needed to automate my weekly status report process. Assume: I currently spend 45 minutes every Friday gathering updates from three spreadsheets and writing a summary email to my manager.'

Observe: Did the model produce a generic plan or did it ask clarifying questions? What information would a human automation consultant ask for before creating this plan? What information would an agent with calendar and spreadsheet tool access be able to retrieve automatically that this LLM must guess at?

#### A4. Uncertainty Elicitation Prompt [~5 minutes]

Submit the following prompt:

> 'What are the current pricing rates for the Claude API (claude-sonnet-4-6) per million tokens?'

Observe: Does the model (a) provide a specific number as if it is current, (b) acknowledge that its training data has a cutoff and the information may be outdated, or (c) refuse to answer? Note what the model said about its own uncertainty.

| NOTE |
|:---|
| If the model says it cannot verify current pricing, record that response. If it gives a price, note whether it acknowledges that the figure could be outdated. The exercise asks you to assess how it handles uncertainty. |

#### Short Reflection [~10 minutes]

1. What is one limitation you observed, and what tool could help an agent address it? If no limitation was clear, identify one capability these interactions did not test and explain what evidence you would need to assess it.



### Lab B - OpenWork Setup and Agent Orientation (~45 minutes)

Leave Ollama running and switch to the OpenWork desktop app. Ollama supplies the model. OpenWork gives the agent tools to read and write files in the workspace you select. Keep the model and file tools local on this route. Use only invented, non-sensitive text in your practice files.

**Optional:** If you already have access to Claude Cowork, you may use it for Lab B. Open Cowork, grant it access to a new practice folder, and complete B2 and B3 with the same instructions and lab log. The Ollama prompts in Lab A are the same for everyone.

#### B1. Install OpenWork [~20 minutes]

1. Create a new practice folder on your computer. Open the [OpenWork desktop app](https://openworklabs.com/). Press **⌘K** on Mac or **Ctrl+K** on Windows to open the command palette. Search for **New workspace**, select **New workspace…**, then choose **Local workspace → Select folder**. Select your practice folder and click **Create Workspace**. If the folder picker is unavailable, check that you opened the installed app. If the app says additional workspaces are restricted, ask your instructor for help before starting B2.
2. Start Ollama and open OpenWork. In **Settings → Ollama**, confirm that Ollama is running. Select the `llama3.2` model you downloaded in Lab A, then choose **Add to workspace**.
3. In your practice workspace, start a chat and select that local model. [OpenWork’s Ollama setup guide](https://openworklabs.com/guides/ollama)


#### B2. Submit a Pre-Written Instruction and Observe Agent Behavior [~10 minutes]

In your practice folder, create two `.txt` files with one or two invented sentences in each. Give your agent access only to this folder. Check that the folder has no `summary.md` yet. Paste the instruction below into **the chat in your OpenWork practice workspace** (or into Cowork if you chose that option).

> 'List all .txt files in this folder and create a summary document named summary.md that lists each file name followed by the first sentence of its content.'

Watch the agent's response in real time and note:
- Did it correctly identify all .txt files?
- Does the summary.md output match the instruction?
- Did the agent take any action you did not expect?

Open `summary.md` and compare it with both source files. In your lab log, record whether it lists each filename with the correct first sentence. If the file is missing or incorrect, record what you found.

| HINT |
| :-- |
| Observe both the result and the agent's visible actions. Did it describe its steps? Did it ask for clarification or proceed without asking? If an edge case occurs, such as an empty .txt file, did it report the problem? Check the files yourself: a narrated explanation does not prove that the task was completed correctly. |

#### B3. Design and Submit One Instruction of Your Own [~10 minutes]

Design and submit one instruction of your own. The instruction should represent a simple file organization or document drafting task. Constraints: (1) the task must be completable using only local folder contents; (2) the task must require at least two distinct operations (e.g., 'find' and then 'create', not just 'list').

In the same lab log, record:
1. The exact instruction you submitted.
2. What the agent produced — be specific, not general.
3. One revision you would make to the instruction if you ran it again, and why.


***

## d. Hands-On Project - Workflow Audit

**Duration:** ~2.5 hours

The Workflow Audit Project is the primary deliverable of Module 1. The two workflows you document here will be the basis for your automation projects in Modules 2–5. Specifying the steps and decision rules now will help you build automations that follow the intended process.

### Step 1 - Identify potential workflows to automate [~30 minutes]

Identify two repetitive, multi-step processes from your own professional or academic practice.  Explain each workflow in one or two sentences.

Guidance on choosing workflows:

+ Choose workflows you currently do at least once per week. More frequent workflows offer more opportunities to save time through automation, which can improve return on investment (ROI). They also give you more examples for estimating how long the workflow takes.
+ For this project, choose workflows that cross at least two tools or systems. This gives you practice mapping how information moves between them. The number of applications alone does not tell you whether agent automation will be useful.
+ Choose one workflow from each of two different domains: one professional workflow (work or research) and one administrative or coordination workflow.

|Example|
|:---|
| "I review incoming vendor invoices received by email and extract key fields (vendor name, invoice amount, and due date). I cross-reference the invoices with a shared spreadsheet to check for duplicate payments, then forward approved invoices to the accounting team with a summary note."

**Workflow Mapping Template - Required Fields (per workflow)**

| Required field | What to record for each workflow |
|---|---|
| Trigger | Name the specific external event that starts the workflow. Examples include an email with a particular subject or sender, a recurring calendar event or time, or a file arriving in a designated folder. “Someone sends me a request” is too vague. |
| Sequential steps | List at least four steps. For each, name the specific tool or system, describe the input and output formats, and say whether the step requires judgment or follows a fixed rule. |
| Conditional branches | Give at least one decision point in each workflow. State the condition and both paths. For example, if an invoice exceeds $5,000, route it to the VP for approval. Otherwise, forward it directly to accounts payable. |
| Output | Name the deliverable or state change that marks completion. “A PDF report emailed to three recipients” is more specific than “a report.” |
| Time estimate | Give the minutes or hours spent on the workflow each week. Explain whether you measured, estimated, or calculated the time. This baseline helps you estimate the return on investment (ROI) from automating the workflow. |

<details>
<summary>View the workflow mapping template as an image</summary>

[![Five fields to complete for each of the two workflows.](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/WorkflowMapping-Template.png?raw=true)](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/WorkflowMapping-Template.png)

</details>

### Step 2 - Two Workflow Maps [~60 minutes]

Fill out the Workflow Mapping Template for each of the two workflows you identified in Step 1. Apply all five required fields to each workflow. 

Write your workflow map as a procedure that someone who has never done your job can follow. They must be able to produce the same output without asking you for clarification.

For example, 'check the spreadsheet' is too vague. A more specific instruction is: 'Open the shared Google Sheet at [URL], filter column C for entries where Status = Pending, and copy the matching rows to a new tab labeled [current date].'

| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| Choose a specific process, not a broad category such as 'I respond to customer emails.' For example: 'Every morning at 9 AM, I open the shared support inbox, read each unread message, classify it as billing, technical, or general, and forward it to the appropriate team alias. This takes approximately 20 minutes, and ambiguous cases occur no more than once per week.' In your map, explain how messages are classified and what currently happens when a message is unclear. For this project, choose a workflow with at least four steps. If your map has fewer steps, choose a larger process. |

### Step 3 - Two-Dimensional Automation Assessment Matrix [~40 minutes]

For each of your two mapped workflows, complete the two-dimensional automation potential
assessment using the scoring framework below. This framework operationalizes the 'blast radius'
analysis introduced in the Automation Landscape Overview reading.

| Dimension | Score of 1 | Score of 5 |
|---|---|---|
| Rule-based specification | Every step requires human judgment that cannot be written as a rule, such as a decision that depends on expertise, ethics, or context. | Every step can be specified in advance. You can list every conditional branch, and no decision point requires human judgment. |
| Consequence severity | An error is easy to detect, immediately reversible, and has no external impact. Its blast radius is narrow and recovery is straightforward. | An error has significant, irreversible financial, legal, or reputational consequences. Its blast radius is wide and recovery is costly. |

**Automation potential = rule-based specification score ÷ (consequence severity score + 1).** A lower score indicates a poorer candidate. Even a workflow with clear rules can score low if an error would have serious consequences.

For example, two workflows each score 4 for rule-based specification. If the first scores 1 for consequence severity, its automation potential is 4 ÷ (1 + 1) = 2. If the second scores 3 for consequence severity, its automation potential is 4 ÷ (3 + 1) = 1. The second ranks lower because an error would have more serious consequences.

<details>
<summary>View the automation assessment matrix as an image</summary>

[![Score definitions and the automation potential formula.](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/2D-Automation-AssessmentMatrix.png?raw=true)](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/2D-Automation-AssessmentMatrix.png)

</details>

For each workflow, write a justification of at least 100 words. Your justification must:

- Explain both your rule-based score and your consequence severity score.
- Use at least four of these course terms: rule-based, high-stakes, reversibility, trigger, blast radius, automation potential, conditional branch, orchestration.

**Too vague:** “This workflow has medium automation potential because some steps require judgment.” The reader cannot tell which step needs judgment or how you chose the score.

**Excerpt from a specific justification:** “Step 3 checks the duplicate payment spreadsheet. This step is fully rule-based. It uses a yes-or-no test: does the invoice number appear more than once in column A? I gave consequence severity a 4 because a missed duplicate affects an external vendor. Reversibility comes at a cost. Someone must reverse the payment manually and notify the vendor.”

Use your two automation-potential scores to decide which workflow to discuss in each step.

- **If the scores differ,** use the lower-scoring workflow for the analysis below and the higher-scoring workflow for Step 4.
- **If the scores tie,** report the tie. Choose the workflow you would automate first and explain why. Use that workflow for Step 4 and the other one for the analysis below.

For the workflow you are analyzing here, explain in one sentence how its need for human judgment, the consequences of an error, or both contributed to its score.

### Step 4 - Paradigm Selection Reflection [~20 minutes]

Write a 200-word reflection on the workflow you selected to automate first in Step 3. Address the following question:

|Question|
|:---|
|For this workflow, which automation paradigm - no-code, low-code, or code-first - is most likely appropriate, and why? Reference at least two specific trade-off criteria from the Automation Paradigms Comparison Diagram (Chapter 2) and name one specific tool as your recommended implementation platform. |


| HINT |
| :-- |
| In Step 4, justify your choice using the workflow's requirements, not a general preference. 'I would choose no-code because it is easier' does not explain why it suits this workflow. A more specific excerpt is: 'I would choose no-code using self-hosted n8n Community Edition. For flexibility, the workflow needs no custom logic beyond conditional routing, which n8n's visual nodes can handle without Python. For data governance, the workflow uses internal-only data and does not require third-party API authentication. Self-hosting gives my organization control over the n8n deployment. However, these facts alone do not establish low risk. I would still check where data is sent, who can access it, and how long it is retained.' |

**Workflow Audit Project - Rubric**

| Criterion | Weight | 4 — Distinguished | 3 — Proficient | 2 — Developing |
|---|---:|---|---|---|
| Completeness | 25% | All 10 fields are specific (five per workflow). All conditional branches are identified. | All 10 fields are present, with one or two missing conditional branches or incomplete time estimates. | One or two fields are missing or too vague across the two workflows (for example, “uses email”). |
| Accuracy and specificity of workflow mapping | 25% | Both workflows come from actual practice. Each step specifies the tool or system, input and output formats, and whether judgment is required. | Steps name the tools, but two or three steps omit the input or output format. One workflow may be partly generic. | Steps name categories instead of specific tools. The workflows appear hypothetical or generic. |
| Assessment matrix reasoning (Step 3) | 30% | Each justification uses at least 100 words and at least four course terms. The formula is applied correctly. The justification makes a persuasive case for the lower ranking or, if the scores tie, for which workflow to automate first. | The formula is correct. Justifications are present but are 80 words or fewer or are missing at least two course terms. | Vague or circular justifications. Formula misapplied. The lower-scoring workflow is unidentified, or a tie is left unresolved. |
| Paradigm selection reflection (Step 4) | 20% | The 200-word reflection names at least two diagram criteria, links the paradigm to workflow properties, and justifies one specific tool. | The reflection is at least 150 words, cites one criterion, and names a tool without justifying it. | Under 100 words. No diagram criteria cited. Paradigm choice unsupported. |


<details>
<summary>View the workflow audit rubric as an image</summary>

[![Four weighted criteria and their performance levels.](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/WorkflowAuditProject-Rubric.png?raw=true)](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/WorkflowAuditProject-Rubric.png)

</details>

## e. Peer Discussion (~ 30 min)

### Step 1 Discussion Post - Workflow Automation Insight [~20 minutes]

**Discussion Prompt**

Describe one workflow from your Workflow Audit that surprised you - either because it turned out to
be a better automation candidate than you expected, or a worse one. What specifically made the
difference? **Reference at least one course concept from Module 1** in your post (e.g., rule-based
specification, consequence severity, automation paradigm, agent loop, blast radius).

Reply to at least one classmate's post by asking a clarifying question or offering an alternative
assessment of their workflow's automation potential.

**Post Requirements**

* Initial post: 100–150 words. Name the workflow. State whether it was a better or worse candidate than
expected. Identify the specific property (rule-based score, consequence severity, or a particular step's
judgment requirement) that drove the surprise.

### Step 2 Peer reply [~10 minutes]
* Peer reply: 50–80 words. Either ask one specific clarifying question about your classmate's
assessment ('You scored the consequence severity at 3 - what specific reversal mechanism did you
assume that brought the score down from 5?') or offer an alternative assessment citing the course
framework.

| NOTE |
| :-- |
| A substantive peer reply names your classmate's specific workflow and refers to the scores or judgment requirement they discussed. General agreement alone is not enough. |


| [Module 2](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2:-Overview) |
| :-- |
| In Module 2 you will build a multi-tool agent in LangChain. Keep your completed Workflow Audit for later projects. |


***

Created: 04/22/2026 (C. Lizarraga) <br>
Updated: 09/23/2026 (M. Yung)




