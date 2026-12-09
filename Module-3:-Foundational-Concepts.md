<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Path-to-AI-Memory.png" alt="Module map from memory and document retrieval to evaluation. A text guide follows." width="900"></p>

**Reading the module map.** Start at the upper left. A model draws on what it learned in training. It can also use information the system retrieves from an external source, such as a department policy.

- **Follow a document** through ingestion, text splitting, embedding, storage, retrieval, and answer generation.
- **Read the scale** as a trade-off between token use and detail. A buffer keeps each message word for word. A summary can save tokens on later turns, but it may lose the exact wording of an earlier request.
- **Follow the right branch** to see what you can test. Change chunk size or overlap, or use maximum marginal relevance (MMR) to select relevant passages with less repetition. Compare the results using faithfulness, answer relevance, context precision, and context recall. For example, to check faithfulness, look for a passage that supports each claim in the answer.

## a. Chapter 1: Parametric vs. Non-Parametric Memory

### i. Chapter 1 Lesson (~12 min)

Suppose your department revised its travel policy yesterday. Asking a language model about the change does not update its **weights**, the values it learned during training. Knowledge stored in those weights is called **parametric memory**. If the policy changed after training, the model might confidently describe an old rule. It can also produce a plausible but unsupported answer, known as a *hallucination*.

Your department can update its policy files without retraining the model. Documents, databases, and other records that a system can look up are forms of **non-parametric memory**. In **retrieval-augmented generation (RAG)**, the system searches those records and supplies relevant passages to the model when it answers.

> #### Why this matters
>
> If the system retrieves last year’s policy, the answer may still be out of date. Even with the right document, check that the passage supports the claim.

| | Parametric memory | Non-parametric memory |
|---|---|---|
| **Where the knowledge comes from** | The model learns patterns during training. Changing the weights requires additional training. | A team can maintain documents, databases, or records available through an API and choose which ones the system may search. |
| **How to check an answer** | An answer based on the weights alone can sound convincing even when it is wrong. It gives you no direct way to trace a claim to its training source. | You can inspect the retrieved passages. Watch for retrieval failure, where the system misses the relevant document, and context overflow, where the material exceeds what the model can take in. Irrelevant passages also consume space. |
| **When it helps** | General language and reasoning tasks, especially on familiar topics well represented in training. | Questions about a current policy, a private record, or information you need to cite or audit. |

Bommasani et al. (2021) explain how broad training data shape the tasks a foundation model can perform. Lewis et al. (2020) show how a model can also draw on an external collection when generating an answer. Their RAG system used an index of Wikipedia passages. A department could use the same principle with its own policy documents.

### ii. Learning Resources
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., ... & Liang, P. (2021). [On the opportunities and risks of foundation models](https://arxiv.org/pdf/2108.07258). arXiv preprint arxiv:2108.07258.

**Video 1: "[What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M)"** - IBM Technology (~6 min)
   * As you watch, notice what the system looks up and what it passes to the model before the model answers.

###  iii. Chapter 1 Quiz

***

## b. Chapter 2: The Six-Stage RAG Pipeline — Architecture, Design Decisions, and Downstream Consequences

### i. Chapter 2 Lesson (~8 min)

Gao et al. (2023) describe Naive, Advanced, and Modular RAG. To see what happens to a document, this course breaks one common design into six stages. The first four prepare a collection for search. The final two run when someone asks a question, such as “Who approves an exception to the travel policy?”

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/SIx-Functional-Stages-RAG.png" width="800" alt="Six stages of document-based RAG. The table below explains what passes between stages and what to check."></p>

| Stage | Input and output | Design decision and consequence |
|---|---|---|
| 1. Document ingestion | A loader turns files, pages or database records into text with metadata. | Check that the loader extracted the exception clause and its source. Later stages cannot find a clause the loader skipped. |
| 2. Text splitting | A splitter divides the text into smaller passages called chunks. | Large chunks can mix several topics. Small chunks can separate a rule from its exception. Some overlap can keep the two together. |
| 3. Embedding generation | An embedding model turns each chunk into a vector of numbers for comparing meaning. | Check how the model represents specialized terms. Vector size also affects storage and search cost. |
| 4. Vector indexing | The system indexes the vectors and keeps a way to recover the associated text and metadata. | Compare latency, scale, storage cost and persistence. A local FAISS index can be saved and reloaded. Chroma supports persistent storage, and Pinecone offers managed storage. Metadata lets you filter by source or date. |
| 5. Retrieval | The retriever embeds the question and selects up to *k* matching passages. | Similarity search can return near-duplicates. Maximum marginal relevance (MMR) balances relevance and diversity. Inspect whether the results include the exception and whether they fit the available context. |
| 6. Augmented generation | The language model receives the question and retrieved passages and generates an answer. | Ask it to cite supporting text or acknowledge missing evidence. Compare the answer with the policy before relying on it. The model can still produce an unsupported answer. |

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Three-RAG-Paradigms2.png" width="800" alt="Three RAG designs, compared in the table below."></p>

| Design | How it searches | When and why to use it |
|---|---|---|
| Naive RAG | Searches once with the original question and passes the results to the generator. | A useful baseline for a small, well-organized collection. Check for irrelevant passages and answers that go beyond the available evidence. |
| Advanced RAG | Can rewrite or split a question before retrieval. HyDE uses a hypothetical answer to guide search. After retrieval, a system can rerank or compress passages. | Try this when ambiguous questions or a varied collection give poor results. Compare any improvement with the extra complexity and time. |
| Modular RAG | Can route a question to different sources and combine components such as keyword search (BM25), vector search, rerankers or a knowledge graph. | Useful when different questions need different sources or search methods. The extra choices take work to maintain and test. |

In the linked notebook, each question triggers a search. With a language model configured, the chain passes the question and labeled passages to the model. Compare this with **agentic RAG**: a system can expose its retriever as a tool, as you saw with tools in Module 2, and let the agent decide when to search.

### ii. Learning Resources
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arxiv:2312.10997, 2(1), 32.
* LangChain Documentation — [Retrieval Guide](https://docs.langchain.com/oss/python/deepagents/retrieval), [Document Loaders](https://docs.langchain.com/oss/python/integrations/document_loaders), [Text Splitters](https://docs.langchain.com/oss/python/integrations/splitters), [Vector Stores](https://docs.langchain.com/oss/python/integrations/vectorstores), [Retrievers](https://docs.langchain.com/oss/python/integrations/retrievers)


**Video 2: "[RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0)"** - KodeKloud (~10 min)
   * Watch focus: The full RAG pipeline - document ingestion, text splitting, embedding generation,
vector store indexing, semantic retrieval, and augmented generation.

**Reading 1: [Langchain Retrieval Documentation](https://docs.langchain.com/oss/python/deepagents/retrieval)**
+ Map each LangChain component to the stage of the RAG pipeline where you would use it: document loaders, text splitters, embedding models, vector stores, and retrievers.

### iii. Chapter 2 Quiz

***

## c. Chapter 3: Conversational Memory Management — Four Patterns

### i. Chapter 3 Lesson (~10 min)

Language models are **stateless**: each call sees only the messages sent with it. An agent therefore has no memory of earlier turns unless the system keeps the conversation and sends the relevant part back with every new message. Memory design is the set of decisions about *what* to keep, *how* to represent it, and *where* to store it.

### The Problem: Why Memory Matters

Consider a customer support agent. A user says "I want to return the blue jacket I ordered last week." Three turns later they ask "What's the refund timeline for that item?" Without memory, the agent has no idea what "that item" refers to. It would have to ask again, breaking the conversation.

### How Memory Works in a LangChain Agent

In Module 2 you built agents with `create_agent`. The agent keeps user messages, model replies, tool calls, and tool results in the messages field of its **state**. Its state can also contain other fields. Memory comes from two pieces:

1. **A checkpointer** saves the state after every step. Each conversation has its own `thread_id`, so one agent can serve many users without mixing their histories.
2. **Middleware** (optional) decides how much of that history the model actually sees, for example by dropping or summarizing older messages.

In this example, both requests use the same thread ID. The checkpointer restores the messages so the agent can use “blue jacket” in the follow-up. The examples assume you have defined a policy-search tool named `search_policies` and configured the model.

```python
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    model="openai:gpt-4o-mini",
    tools=[search_policies],          # a policy-search tool you have already defined
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "customer-42"}}
agent.invoke({"messages": [{"role": "user", "content": "I want to return the blue jacket."}]}, config)
agent.invoke({"messages": [{"role": "user", "content": "What's the refund timeline for that item?"}]}, config)
```

### The Four Memory Patterns

No single pattern is best. Each one trades token cost against context fidelity:

| Pattern | How it works | History sent with each model request | Best use case | Implementation with `create_agent` |
| :-- | :-- | :-- | :-- | :-- |
| **Buffer** | Keeps every message verbatim | Entire thread, within the model’s input limit | Short conversations where full fidelity matters — e.g., medical record review, compliance dialogue | Checkpointer only (as above) |
| **Window** | Keeps recent exchanges | Window of recent messages. Token count depends on message length. | Customer support, coding assistants — recent context matters most | A small `@before_model` middleware that trims old messages (example below) |
| **Summary** | Replaces older messages with an LLM-written summary | Summary plus a small number of recent messages | Long, multi-session discussions where decisions must persist but exact wording need not | `SummarizationMiddleware` keeping very few recent messages |
| **Hybrid** | Rolling summary of older turns + verbatim recent turns | Summary plus a larger recent exchange history | Long, dense conversations (debugging, iterative drafting) needing both recency and long-range context | `SummarizationMiddleware` keeping a larger recent buffer |

**Window memory: keep only the most recent messages**

```python
from langchain.agents.middleware import before_model
from langchain.messages import RemoveMessage
from langgraph.graph.message import REMOVE_ALL_MESSAGES

@before_model
def window_memory(state, runtime):
    """Keep complete exchanges within a soft six-message window."""
    messages = state["messages"]
    # Begin at a user message so tool requests and their results stay together.
    starts = [i for i, msg in enumerate(messages) if msg.type == "human"]
    if not starts:
        return None
    prefix = messages[:starts[0]]
    available = 6 - len(prefix)
    # Keep the current exchange even if its tool calls exceed the soft limit.
    start = next((i for i in starts if len(messages) - i <= available), starts[-1])
    if start == starts[0]:
        return None
    return {"messages": [RemoveMessage(id=REMOVE_ALL_MESSAGES), *prefix, *messages[start:]]}

agent = create_agent(model="openai:gpt-4o-mini", tools=[search_policies],
                     middleware=[window_memory], checkpointer=InMemorySaver())
```
The limit here counts messages. A long tool exchange can exceed six messages, so check the model’s token limit separately.

**Summary and Hybrid memory: summarize older turns**

```python
from langchain.agents.middleware import SummarizationMiddleware

hybrid = SummarizationMiddleware(
    model="openai:gpt-4o-mini",       # the model that writes the summary
    trigger=("tokens", 3000),         # summarize once the history exceeds ~3,000 tokens
    keep=("messages", 10),            # Hybrid: keep the 10 most recent messages verbatim
)                                     # Summary: use a much smaller keep, e.g. ("messages", 2)

agent = create_agent(model="openai:gpt-4o-mini", tools=[search_policies],
                     middleware=[hybrid], checkpointer=InMemorySaver())
```

An LLM writes the summary. Over several rounds, it may drop a name, change a number, or alter the meaning of someone’s words. This gradual change in meaning is called *semantic drift*. Check that the details your application needs survive each round.

### Persistent Memory Across Sessions

`InMemorySaver` keeps memory only while the program runs. To keep conversations across restarts, use a database-backed checkpointer. The interface is the same:

```python
import sqlite3
from langgraph.checkpoint.sqlite import SqliteSaver      # pip install langgraph-checkpoint-sqlite

conn = sqlite3.connect("agent_memory.db", check_same_thread=False)
agent = create_agent(model="openai:gpt-4o-mini", tools=[search_policies],
                     checkpointer=SqliteSaver(conn))
```

To resume a conversation after restarting Python, reopen the same database file and reuse the conversation’s thread ID. In Colab, the file must also survive a runtime reset.

Production systems typically use a server database such as PostgreSQL in the same way. Module 5 returns to the data governance decisions that come with storing conversations. Which messages will your team keep, for how long, and who can read them?

### Looking Ahead: Memory in Multi-Agent Systems

`create_agent` is built on LangGraph, so the message state you used here is already a LangGraph state. In Module 4 you will extend that state with your own typed fields and share it among several agents. The memory patterns from this chapter carry over unchanged.

> [!NOTE]
> **Choosing a memory pattern: token cost and context fidelity** <br>
> If a medical record review agent needs every message exactly as written, Buffer keeps that detail while the history fits in the context window. Sending the full history costs more tokens as it grows. A support team handling thousands of long chats a day might choose Window or Hybrid memory to limit that cost. The trade-off is that the agent can lose earlier details.


> [!TIP]
> **Older code.** Tutorials written before LangChain 1.0 often implement memory with `RunnableWithMessageHistory` or with classes such as `ConversationBufferMemory` and `ConversationSummaryMemory`. The four patterns are the same; only the mechanism differs. New work in this course uses checkpointers and middleware, as shown above.

### ii. Learning Resources

* LangChain Documentation — [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory): checkpointers, trimming, deleting, and summarizing messages.
* LangChain Documentation — [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in): `SummarizationMiddleware` and related options.
* LangChain Documentation — [Agents](https://docs.langchain.com/oss/python/langchain/agents): how `create_agent` manages state.
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997.

### iii. Chapter 3 Quiz


***

## d Chapter 4: Retrieval Optimization and Context Window Management

### i. Chapter 4 Lesson

Suppose you ask who can approve an exception to the travel policy. The first four search results repeat the same disclaimer. All four use space in the model’s context window, yet none supplies the approval rule. Instructions, the question and earlier messages also take up space. The system must leave room for the answer. Two choices affect what evidence reaches the model: how documents are split and which passages the system retrieves.

**Chunking strategy selection**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Chunking-Strategy-Selection.png" width="800" alt="Four ways to split documents for retrieval. The table below explains each choice and its risks."></p>

| Strategy | How it works and when to use it | What to check |
|---|---|---|
| Fixed size | Split uniform text after a set number of characters or tokens, with optional overlap. | A boundary can separate a rule from its exception. |
| Recursive character splitting | Try progressively finer boundaries. The default order is blank line → newline → space → individual character. Useful for documents with uneven paragraph lengths. | An oversized paragraph or sentence can still be split. Inspect actual chunks. |
| Semantic chunking | Compare embeddings of neighboring sentences and split where meaning shifts. Useful for a report with several topics. | Embedding sentences costs time and can produce too many short chunks in dense material. |
| Sentence window | Retrieve a matching sentence, then include surrounding sentences in the generation prompt. Useful when a precise match needs more context. | Check the chosen window. Too little text can omit a condition, while too much uses space needed elsewhere. |

**Retrieval methods and context compression**

* **Similarity search and maximum marginal relevance (MMR).** Similarity search ranks chunks by their match to the question. If the top results repeat a disclaimer, try MMR. It balances relevance with diversity among the selected passages. Check that the new passages still answer the question.
* **Metadata filtering.** To search policies published after 2023, restrict the search to records tagged with the appropriate category and date. Missing or incorrect tags can exclude the very document you need.
* **Reranking.** After initial retrieval, a cross-encoder scores the question and each candidate together. Compare the new ordering and the extra processing time with the original results.
* **Context compression.** LLMLingua uses a smaller language model to help select which parts of a prompt to retain, down to individual tokens. Compare input tokens, total response time, and answer quality. Check that the shorter context still includes any exception, date or qualification the answer needs.

> [!NOTE]
> **Practitioner tip:** <br>
> When optimizing RAG, vary one parameter at a time (chunk size, retrieval method). Hold all others constant, and measure the impact on RAGAS metrics (covered in Chapter 5).
> If you change both chunk size and retrieval method in the same run, you cannot tell which change affected the score.

### ii. Learning Resources

* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arxiv:2312.10997, 2(1), 32. Selected passages: §II-B (Advanced RAG), §III-B (indexing), and §IV-A (reranking and compression).
* LangChain Expression Language [LCEL Documentation](https://www.langchain.com/blog/langchain-expression-language)
* Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) (for optimization feedback loops)

### iii. Chapter 4 Quiz

***

## e. Chapter 5: RAGAS Evaluation — From Subjective Impression to Structured, Reproducible Diagnosis

### i. Chapter 5 Lesson

Es et al. (2024) introduced RAGAS (Retrieval Augmented Generation Assessment) to automate parts of evaluation. You can test a change to a pipeline using the same questions as before. A language model helps score the responses. Inspect individual examples when a score changes or the judge’s decision seems surprising.

Es et al. ask three questions. **Faithfulness:** Do the retrieved passages support the answer’s claims? **Answer relevance:** Does the answer address the question? **Context relevance:** How much of the retrieved text is useful for answering the question?

This course uses the first two metrics and two others from the RAGAS library. **Context precision** checks whether useful passages rank near the top. **Context recall** checks how much of a reference answer the retrieved passages support. For that check, you need reference answers for your test questions.

**Four metrics used in this course**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Four-RAGAS-Metrics.png" width="800" alt="Four RAGAS metrics. Use the table below for their interpretation, including how ranking affects context precision."></p>

| Metric | What it checks | Where to look when a score drops |
|---|---|---|
| Faithfulness | Which claims in the answer are supported by the passages supplied to the model? | Compare each claim with the passages. A correct fact can still be unsupported in this answer. |
| Answer relevance | Does the answer address what the user actually asked? The paper compares the original question with questions inferred from the answer. | Identify the part of the question the answer missed. An answer can stay on topic and still miss the request. |
| Context precision | How early do useful passages appear in the ranked results? A useful passage near the top counts more than the same passage buried below irrelevant results. | Inspect the ranked list before changing retrieval, filtering or reranking. |
| Context recall | How much of the information in the reference answer do the retrieved passages support? | Identify the missing reference fact. Check whether its source was available, indexed and retrieved. |

**Three failure modes to investigate**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Three-RAG-Failure-Modes.png" width="800" alt="Three possible failure modes. The checks below distinguish missing evidence, unsupported claims and excess context."></p>

| What you observe | What to inspect | What to test |
|---|---|---|
| **Hallucination.** A plausible answer includes an unsupported claim. | Compare the claim with the exact text the generator received. Was the relevant evidence there? | If it was present, test a grounding instruction. If it was absent, investigate retrieval. |
| **Possible retrieval failure.** The answer uses the available evidence faithfully but misses a required fact. | Find the missing fact in the reference answer. Inspect the collection, chunks and query. | Try a different query, chunk boundary or retrieval depth, then check whether the needed passage appears. |
| **Context irrelevance or overflow.** Irrelevant passages may outrank useful ones, or the input may exceed the context window. | Check the ordering, token count and any truncation separately. A low precision score alone cannot establish overflow. | Test filtering, MMR, reranking or compression according to the observed problem. Compare the revised passages and answer. |

### ii. Learning Resources

* Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158)
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arxiv:2312.10997, 2(1), 32.

**Reading 5 — Es et al. (2024): RAGAS Framework [~15 min]**
* Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). *Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations*, 150–158.
   * Read: Abstract and Sections 1–3.
   * Extract: How does the paper measure faithfulness, answer relevance, and context relevance? Which one captures the failure of an answer that sounds plausible but contradicts the retrieved documents?
   * Compare the paper’s context relevance with context precision and context recall in the table above. What can ranking tell you about the passages you retrieved? What can a reference answer tell you about evidence you missed?


### iii. Chapter 5 Quiz


***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 08/10/2026 (M. Yung)