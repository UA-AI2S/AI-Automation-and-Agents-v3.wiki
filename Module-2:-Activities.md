<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Journey-to-AI-Agency.png" width=900>

## a. Self-Check Prompts [~30 min]

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've  learned. If you're unsure how to answer, revisit the relevant reading before continuing.

1. In your own words, explain the key structural difference between Chain-of-Thought and ReAct. What specific capability does ReAct add, and what is the computational cost of that addition?
2. Sketch a diagram showing the information flow through a tool-calling agent during a single reasoning episode. Include:
   - the LLM backbone
   - the tool registry
   - the action executor
   - the memory module

   Use arrows to show the direction of information flow between components. Label each arrow with the information being passed.
3. Identify two concrete task characteristics that would cause you to select Tree of Thoughts over ReAct. Explain your reasoning.

## b. Lab Exercise (~2 hrs)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| The lab runs in Google Colab. You need a Google account, but no paid Colab subscription. You also need access to a model that supports tool calls.<br><br>Eligible University of Arizona users can use AI Assistant within their workspace's usage allowance. OpenAI and other OpenAI-compatible services are alternatives; access and costs depend on the service. Follow Section 1A of the notebook for connection settings and keys.<br><br>For self-hosted Ollama, use a tool-capable model on a server your notebook runtime can reach. See the model setup section in the notebook. |

In this lab, you will build a working multi-tool
LangChain ReAct agent from the provided skeleton code.

The required lab retrieves information from a dated practice packet supplied with the notebook, then uses Python for calculations. Each record includes its source and reference date. These are historical practice records, not current web results. The packet covers AI papers, Tokyo population and an exchange rate. No search account or search server is required; model access still uses your chosen service. Live web search is an optional extension, separate from the required comparisons.

Change code only in the designated extension zones, except for edits explicitly requested in the setup instructions. Each lab step focuses on one learning objective. Keeping the rest of the code unchanged helps you see which design decision caused a change in the agent’s behavior.

**Open the lab notebook:** [Module-2-Guided-Lab-Notebook-LangChain-1.3.14.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/materials/module2/Module-2-Guided-Lab-Notebook-LangChain-1.3.14.ipynb)

### Notebook Flow Summary

The notebook walks you through a complete ReAct agent build sequence in four phases:

1. Environment setup and first run of a baseline single-tool agent.
2. Multi-tool extension by adding a Python REPL and testing tool selection behavior.
3. Error-handling implementation to improve failure recovery and robustness.
4. Prompt engineering refinements using system instructions and few-shot demonstrations.

All detailed instructions, checks, and logging prompts are embedded directly in the notebook.

| WHAT TO SUBMIT |
| :-- |
| **Notebook submission**: In the LMS assignment, submit `[learner_lastname]-Module2_Lab.ipynb` with your completed extension code for all four steps. Run the required code cells for your chosen model setup and all four lab steps. Keep the requested outputs and tool traces visible, including Step 3's deliberate failure. Complete the notebook's submission checklist. Include your Agent Instruction Log with entries for all four steps. If the log is in the notebook, no separate copy is needed. Otherwise, submit the log file or Google Doc link with the notebook.|


## c. Hands-on Project: Add Your Own Tool (~2 hours)

In this final lab extension, you will add a tool of your own choosing to the agent and test how it changes behavior. Choose a tool that could realistically support your own domain or workflow. A strong example is a document retrieval tool that searches a folder of PDFs, policy files, or contract documents. Other possibilities include a spreadsheet reader, calendar tool, or simple database lookup tool.

Keep your completed guided lab as `[learner_lastname]-Module2_Lab.ipynb`. Make a copy for this project and name it `[learner_lastname]-Module2_Project.ipynb`. Keep the guided-lab submission unchanged and submit the extended project copy separately. Record the project observations requested below in Markdown cells in the project notebook.

### What to do

1. Define a new tool with a clear purpose, input format, output format, and one failure condition.
2. Add a short tool description that helps the agent decide when to use it.
3. Connect the tool to the agent and run three prompts:
   - one where the tool should be used
   - one where it should not be used
   - one where the agent must choose between the new tool and an existing tool
4. Compare the agent's behavior before and after adding the tool, and note which description wording made the tool selection more reliable.
5. Document three behavioral constraints for your agent, the mechanism that enforces each (system prompt, tool description, few-shot example, or `response_format`), and how you tested it.

This project is designed to help you transfer the lab from the sample workflow to a more realistic use case in your own area of study or work.

| WHAT TO SUBMIT |
| :-- |
| **Notebook submission**: In the LMS assignment, submit the `.ipynb` file with your completed extension code (all five project steps listed above). Run the code needed for all five project steps. Keep the requested outputs visible, including the results of the three test prompts and the tests for your three behavioral constraints and any tool requests or errors shown. Filename: `[learner_lastname]-Module2_Project.ipynb`.|

## d. Project proposal and peer review (~1 hr)

### Part 1: Discussion Post with Project Proposal

Your discussion post will be a Project Outline for your final agent proposal.  It should contain the following sections.

**Section 1 — Target Domain Agent Application**

* State the specific application (not just the domain). Not: 'a legal assistant'. Yes: 'an
agent that reviews employment contracts for non-compete clause enforceability under
California law'.
* Identify the intended user and use context: who will interact with this agent, in what
professional setting, and with what prior AI literacy level?

**Section 2 — Reasoning Architecture Selection with Preliminary Justification**

* Specify one of the four Module 2 paradigms (CoT, ReAct, ToT, LATS). Do not say "I haven't decided"; commit to a choice with a preliminary justification, even if you expect to revise it after peer feedback.
* Provide a two-sentence justification that references at least one assigned reading.
Example: 'I selected ReAct because this task needs current contract precedents from legal databases, and each result may call for another targeted search. Yao et al. (2022) show how ReAct can retrieve information during reasoning, a capability CoT alone does not provide; this supports my choice because...'

**Section 3 — Proposed Tool Set**

* List at minimum two tools with one-sentence descriptions each. Include: the tool name,
what external system it connects to, and the type of input it accepts.
* Based on your tool-description experiments in the guided lab and the Add Your Own Tool project, identify one proposed tool whose description you expect to revise. Explain why.

**Section 4 — Primary Architectural Trade-Off**

* Identify the single most significant trade-off you are accepting with your design choices.
A trade-off involves two competing properties, not just a limitation. Example: 'By
selecting ReAct over ToT, I prioritize lower token cost and faster inference time,
accepting a lower ceiling on reasoning depth for multi-hypothesis tasks. This is
appropriate given the intended deployment in a high-volume commercial context where
inference cost is a primary constraint.'
* In your Architectural Specification Brief, explain your choice using all six [Chapter 5 reading-guide criteria](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-5-lesson--the-six-dimension-trade-off-framework): task complexity / state space, computational cost / latency, accuracy requirements, interpretability / auditability, tool use requirements, and safety / regulatory risk.

| HINT |
| :-- |
| The most common error in the project proposal is describing what the agent will do rather than why the architecture is appropriate for it. 'The agent will retrieve legal documents and analyze them for compliance issues' describes a capability. 'ReAct is more appropriate than CoT for this agent because compliance analysis requires iterative retrieval: each retrieved document may reveal a new clause requiring a subsequent targeted search. CoT cannot support this retrieval because it has no mechanism for tool invocation' describes an architectural justification. Use the second example as a model for explaining your architectural choice. |

### Part 2: Give feedback to two classmates on their proposal

Reply to two different classmates in the LMS discussion thread. Write at least 100 words per reply.

Focus on a design choice that is well supported or needs further explanation. Explain why, referring to specific details in the proposal. Consider how the reasoning architecture, proposed tools, or main trade-off fit the application, intended users, and use context. Offer a question or practical suggestion that would help your classmate strengthen the proposal.

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Peer Discussion thread. 150–200 words. Due before the reply deadline. |
| **Two Peer Replies**: each ≥100 words, substantive engagement as specified above. Due by the module deadline. |

***

Created: 05/13/2026 (C. Lizárraga) <br>
Updated: 09/29/2026 (M. Yung)


