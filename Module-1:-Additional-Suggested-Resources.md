## Generative AI foundations

*Key Definitions & Concepts*

* **Generative AI & LLMs:** AI that creates diverse content (text, code, images) from prompts, typically powered by Large Language Models (LLMs) that are pretrained on massive amounts of unstructured data.
* **Transformer Models:** The underlying architecture of modern LLMs that uses parallel processing and "self-attention" mechanisms to understand the contextual relationships between words.
* **Transfer Learning & RAG:** Transfer learning uses knowledge from a pretrained model for a new task. Fine-tuning, or training the model further on task-specific data, is one approach. Retrieval-Augmented Generation (RAG) supplies relevant external information as context for the model's answer.
* **Alignment:** The process of ensuring a model's outputs safely meet user expectations, often achieved through Reinforcement Learning from Human Feedback (RLHF).
* **Model Ecosystem:** Developers can choose between highly capable proprietary models (like GPT-4), transparent open-source models, and highly efficient Small Language Models (SLMs) that require less computational power
* **Prompt Engineering:** The technique of carefully crafting inputs to guide the LLM using clear instructions, personas, delimiters, and step-by-step logic

**Connections to AI Agents**. Understanding these generative AI concepts is the bedrock of developing AI agents
* The LLM acts as the core reasoning engine for the agent, allowing it to perform complex tasks that were once exclusive to humans
* Furthermore, prompt engineering is the primary method developers use to program how an agent behaves and makes decisions
* Advanced techniques like RAG are also critical for agents, as they overcome an LLM's static training data by allowing the agent to actively retrieve external, up-to-date information while completing its goals

## Main Types of Agents

* **Simple Reflex Agents:** React only to immediate sensory inputs using basic "if-then" rules. They lack memory, making them easy to build but ineffective in unpredictable environments.
* **Model-Based Reflex Agents:** Maintain an internal model of their environment to predict the outcomes of their actions before making decisions. They adapt better to changes but are computationally expensive.
* **Goal-Based Agents:** Proactively plan and evaluate sequences of possible actions to achieve specific objectives, enabling high levels of autonomy.
* **Utility-Based Agents:** Weigh multiple scenarios using a "utility function" to select actions that optimize complex criteria like cost, quality, or time.
* **Learning Agents:** Continuously improve their performance by analyzing past experiences and feedback, though they require vast amounts of data and are resource-intensive.
* **Hierarchical Agents:** Work in a tiered structure where top-level agents set goals and delegate tasks to lower-level agents. This streamlines execution but can create rigid systems that are hard to repurpose.

A major takeaway from this is that as AI technology advances, these strict boundaries are blurring. Developers are increasingly building hybrid agents that combine the strengths of various approaches.

## Developing AI agents

**Development Environments & UI Tools**
* **Jupyter Notebook & Google Colab:** Web-based environments that allow you to combine live code, visualizations, and text. Colab operates in the cloud and provides free access to powerful hardware like GPUs.
* **VS Code:** A highly customizable code editor that acts as a full integrated development environment (IDE).
* **Streamlit & Gradio:** Rapid development tools that let you easily build interactive, web-based user interfaces for your AI models using just a few lines of Python.

**Foundational Platforms & Languages**
* **Hugging Face:** An open-source community hub where developers can access and share thousands of pre-trained models, datasets, and libraries.
* **Python:** The dominant programming language for AI development, favored because of its extensive ecosystem of machine learning libraries.

**Deploying and Customizing LLMs**
* **Deployment Options:** Developers can access LLMs via cloud APIs (like OpenAI) for high scalability, or run models entirely locally using tools like Ollama to prioritize data privacy and reduce costs.
* **Fine-Tuning:** The process of taking a general, pre-trained model and training it further on a smaller, task-specific dataset to make it highly specialized.
* **Retrieval-Augmented Generation (RAG):** A technique that retrieves relevant information from external sources and supplies it to an LLM as context for an answer. It can reduce hallucinations (made-up facts), but does not guarantee accuracy. The retrieved information is only as current as its sources.

## What is an Agent? and how differs from other technologies

An LLM-based AI agent uses a large language model (LLM) to interpret information and decide which actions to take toward a goal. The system carries out those actions and uses the results to decide what to do next. This section focuses on LLM-based agents; the agent types introduced above do not all require an LLM.

Here is how an agent differs from other familiar technologies:
* **Chatbot:** A chatbot provides a conversational interface. Some only generate replies; others are interfaces to agents that can use tools and carry out tasks. To recognize an agent, examine what the system does, not whether it uses chat.
*   **API Call:** An API is simply a gateway used to request and exchange data between software. An agent *uses* APIs as tools to perform actions, but the API itself possesses no reasoning or autonomy.
*   **Rule-Based Automation Script:** Automation scripts (like traditional RPA) follow a rigid, developer-specified sequence of "if-then" rules. Agents can adapt to highly unstructured inputs and decide their own control flow at runtime.
* **Search Engine:** A search engine retrieves and ranks information relevant to a query. It can use machine learning to interpret queries and rank results. An agent can use a search engine as a tool, then use the results to decide what action to take next toward its goal.

The core functioning of an agent relies on a continuous cycle, often modeled after the ReAct (Reasoning and Acting) loop:

**1. Perceive:** The agent receives an input or gathers current state information from its environment, such as a user prompt or system event.

&rarr; **2. Plan (Thought):** The LLM acts as the reasoning engine to analyze the context, break the problem into steps, and determine which tool is most appropriate to use next.

&rarr; **3. Act (Action):** The agent executes the chosen tool—like calling an API, running a script, or querying a database—using the parameters it decided on.

&rarr; **4. Observe (Observation):** The tool returns a result, which is fed back into the agent's context window. The agent evaluates this new information to decide if the goal is met or if the loop must repeat.

## Automation Paradigms

The three major automation paradigms progress from highly accessible visual builders to fully programmable environments:

*   **No-Code (e.g., an n8n workflow built without custom code):** These tools let users connect and configure ready-made steps in a visual interface. This can help people without programming experience prototype simple workflows quickly. Some no-code tools support non-linear logic, such as routing a purchase request to different approvers based on its amount. More complex rules may require custom code if the platform’s built-in steps cannot implement them. For no-code tools that use task-based cloud pricing, check how costs change as the number of billable tasks grows. These charges can become substantial at high volumes. Assess data governance by checking where the workflow runs and which third parties receive data. Also consider vendor lock-in: how difficult would it be to move the workflow and its data to another platform?
*   **Low-Code:** These tools combine visual workflow building and ready-made steps with custom code. Programming skills are needed for the custom parts. Depending on the platform, custom code can extend support for multi-agent workflows, complex state management and API integration. When a low-code tool supports self-hosting or local models, the organization can reduce its reliance on provider-hosted processing. This supports data governance while still allowing external services when needed. Check which third parties receive data. To compare costs at high volumes, include usage charges, hosting costs, and staff time for development and maintenance.
*   **Code-First (e.g., Python workflows built with LangChain or CrewAI, or custom Python agents):** Developers build the workflow mainly by writing code, which requires programming skills. They can reuse libraries and frameworks while controlling the system's architecture, reasoning logic and tool integration. Organizations can run code-first automation on private infrastructure with local, open-weight models without requiring the automation or model provider to process the data. This supports data governance while still allowing external services when needed. Private hosting alone does not guarantee complete data privacy; the organization must also check how the system handles and shares data. Whether code-first is more cost-efficient at scale depends on usage charges, hosting costs, and staff time for development and maintenance.

**Comparing n8n's visual workflow builder with LangChain's Python framework**

<section class="workflow-comparison" aria-labelledby="workflow-title"><header><p class="eyebrow">Choosing an approach</p><h3 id="workflow-title">Visual flows and programmatic control: choosing an AI workflow</h3><p>Compare n8n’s visual builder with LangChain used directly in Python. Both can connect AI models to other systems. The difference here is how you build and maintain the workflow.</p></header><section class="shared-task" aria-labelledby="workflow-task"><h4 id="workflow-task">One task, two ways to build it</h4><p>Read a record from a customer relationship management (CRM) system, pass it to an AI model, then save the result in a database.</p></section><div class="workflow-grid">
<section class="workflow-panel" data-panel="n8n" aria-labelledby="workflow-n8n"><h4 id="workflow-n8n">n8n: visual workflow</h4><p class="representation-label">Conceptual node sequence</p>
<ol class="node-sequence"><li>Read CRM record</li><li>Call AI model</li><li>Save result to database</li></ol>
<dl>
<div><dt>Visual canvas</dt><dd>Connect and configure nodes with drag and drop. Nodes can connect services through APIs (interfaces that let programs exchange data), call models and process results.</dd></div>
<div><dt>Business logic and AI</dt><dd>Combine deterministic rules, which follow predefined conditions, with probabilistic AI outputs, which can vary.</dd></div>
<div><dt>Operational pipelines</dt><dd>Ready-made integrations can reduce repetitive connection code when linking a CRM, an AI model and a database.</dd></div>
</dl></section>
<section class="workflow-panel" data-panel="langchain" aria-labelledby="workflow-langchain"><h4 id="workflow-langchain">LangChain: code-first workflow</h4><p class="representation-label">Python-style outline; not runnable code</p>
<pre><code>record = read_crm_record()
result = call_ai_model(record)
save_to_database(result)</code></pre><p class="code-note">These function names describe the steps. They are placeholders, not LangChain API calls.</p>
<dl>
<div><dt>Code-first interface</dt><dd>Write the workflow in Python or JavaScript, combining reusable components for prompts, models and tools. This comparison uses Python.</dd></div>
<div><dt>Orchestration and state</dt><dd>For finer control, LangChain can work with LangGraph. Orchestration determines which steps run next; state is the information carried between steps.</dd></div>
<div><dt>Custom AI applications</dt><dd>Build custom agents, including workflows that coordinate multiple agents. Retrieval-augmented generation (RAG) adds retrieved information to the model’s context to help it answer.</dd></div>
</dl></section>
</div><p class="example-note">This fixed sequence illustrates the interface difference. An AI step alone does not make the workflow an agent.</p>
<section class="comparison-table" data-panel="comparison" aria-labelledby="workflow-table"><h4 id="workflow-table">Interface, strengths and skills</h4><table role="table"><caption class="sr-only">Interface, strengths and skills for each approach</caption><thead role="rowgroup"><tr role="row"><th role="columnheader" scope="col">Feature</th><th role="columnheader" scope="col">n8n visual builder</th><th role="columnheader" scope="col">LangChain in Python</th></tr></thead><tbody role="rowgroup">
<tr role="row"><th role="rowheader" scope="row">Primary interface</th><td role="cell" data-label="n8n visual builder">Connected nodes, with custom code when needed.</td><td role="cell" data-label="LangChain in Python">Python code using reusable framework components.</td></tr>
<tr role="row"><th role="rowheader" scope="row">Core strength</th><td role="cell" data-label="n8n visual builder">Ready-made service connections; less repeated integration code.</td><td role="cell" data-label="LangChain in Python">Programmatic control over prompts, tools and workflow behaviour.</td></tr>
<tr role="row"><th role="rowheader" scope="row">Skills needed</th><td role="cell" data-label="n8n visual builder">Configure nodes and understand the data flow. Programming skills are needed for custom code.</td><td role="cell" data-label="LangChain in Python">Programming skills to build and maintain the workflow.</td></tr>
</tbody></table></section><section class="choice-notes" aria-labelledby="workflow-notes"><h4 id="workflow-notes">Keep the comparison in context</h4><dl>
<div><dt>Overlapping uses</dt><dd>n8n also supports agents and RAG. These examples describe useful applications, not exclusive categories. Both approaches need testing and maintenance before use in production.</dd></div>
<div><dt>Choosing an approach</dt><dd>Use workflow requirements, team skills and data governance to guide the choice. Check where data is processed and which third parties receive it.</dd></div>
<div><dt>Licensing vocabulary</dt><dd>Fair-code describes n8n’s source-available licensing model, which restricts commercial use. It is separate from no-code, low-code and code-first development.</dd></div>
</dl></section><footer><p>Course illustration. The paired node sequence and Python-style outline are conceptual examples, not product screenshots or runnable instructions.</p><details><summary>Sources for this comparison</summary><ul>
<li><a href="https://docs.n8n.io/build/code-in-n8n.md">n8n: nodes and custom code</a></li>
<li><a href="https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/">n8n: AI Agent node</a></li>
<li><a href="https://docs.n8n.io/build/integrate-ai/understand-ai-components/retrieve-relevant-context.md">n8n: RAG</a></li>
<li><a href="https://github.com/n8n-io/n8n-docs/blob/main/docs/n8n-community-license/README.md">n8n: licensing terminology</a></li>
<li><a href="https://docs.langchain.com/oss/python/langchain/overview">LangChain: Python</a></li>
<li><a href="https://docs.langchain.com/oss/javascript/langchain/overview">LangChain: JavaScript</a></li>
<li><a href="https://docs.langchain.com/oss/python/langgraph/overview">LangGraph: orchestration and state</a></li>
<li><a href="https://docs.langchain.com/oss/python/langchain/multi-agent">LangChain: multi-agent patterns</a></li>
<li><a href="https://docs.langchain.com/oss/python/deepagents/retrieval">LangChain: retrieval</a></li>
</ul></details></footer></section>

## Transitioning from a no-code prototype to low-code or code-first development

Transitioning from a no-code prototype (like a Zapier workflow) to low-code or code-first development usually happens when your project hits limits in complexity, cost-scaling, or data governance.

Here is a straightforward plan to make the transition:

*   **Document your working prototype:** Before moving anything, clearly define the exact triggers, data transformations, and AI prompts that are currently working in your no-code setup.
*   **Select your development approach:** If you want to keep a visual interface but need more advanced data routing and lower scaling costs, tools like Make or n8n are excellent choices. If your workflow requires complex reasoning or multiple AI agents collaborating, a Python-based framework like LangChain or CrewAI is the better route.
*   **Rebuild modularly:** Break your workflow down into independent tools and actions. Low-code platforms and code-first frameworks allow you to use pre-built components for standard tasks while giving you the flexibility to write custom Python or JavaScript for the complex steps.
*   **Implement explicit error handling:** No-code tools often hide error handling. In your selected platform or framework, take advantage of the ability to build custom routing for API failures, retries, and human-in-the-loop fallback logic.

## Code-first examples using Python frameworks

**LangChain**

Here is a quick code example showing how to define and connect a tool in LangChain:

```python
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

# 1. Define a tool using the @tool decorator
@tool
def add_numbers(x: int, y: int) -> int:
    """Adds two numbers and returns the sum."""
    return x + y

# 2. Initialize the LLM and bind the tool
llm = ChatOpenAI(model_name="gpt-4o")
llm_with_tools = llm.bind_tools([add_numbers])

# 3. Ask a question; the model may request a tool call
messages = [HumanMessage("What is 11 + 49?")]
ai_msg = llm_with_tools.invoke(messages)
```

The `@tool` decorator creates a tool from the Python function, including a description and an input schema that specifies the inputs it accepts. `bind_tools` makes that information available to the model. The model may respond with a tool-call request, but this example does not run `add_numbers` or return its result to the model. Additional code is needed to complete those steps.

**CrewAI**

Here is a clean example using **CrewAI**, a popular agent framework where you build agents primarily by defining their roles and goals in natural language.

```python
from crewai import Agent, Task, Crew

# 1. Define the Agent
researcher = Agent(
    role='Market Researcher',
    goal='Gather insights about current AI trends',
    backstory='You are an analytical researcher who loves data.',
    verbose=True
)

# 2. Define the Task
research_task = Task(
    description='Research current AI automation trends.',
    expected_output='A short summary of AI trends.',
    agent=researcher
)

# 3. Form the Crew and execute
crew = Crew(
    agents=[researcher],
    tasks=[research_task]
)

result = crew.kickoff()
```

In this Python example, you do not have to write every decision step yourself. You define the agent's role, goal and backstory, assign it a task, and CrewAI coordinates execution using the LLM. This example includes no search tool or current sources, so do not assume its summary reflects the latest AI trends.





***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 05/09/2026 (C. Lizárraga)
