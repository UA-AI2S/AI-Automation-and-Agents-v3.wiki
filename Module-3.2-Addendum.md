# Module 3.2 Reading Guides
## Total Recall: Memory Architectures and Retrieval-Augmented Generation

These reading guides accompany the assigned sources for each chapter of Module 3. Work through the guiding questions as you read — they focus your attention on the concepts the chapter lessons, labs, and quizzes will assess. Complete the extraction tasks embedded in each guide before moving to the next chapter.

---

## Reading Guide 1 — Chapter 1: Parametric vs. Non-Parametric Memory

**Sources covered:**
- Bommasani, R., et al. (2021). On the opportunities and risks of foundation models. *arXiv:2108.07258*. *(Section 2.1 only)*
- Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *NeurIPS 2020*. *(Abstract + Sections 1–2)*
- Video 1: "What is Retrieval-Augmented Generation (RAG)?" — IBM Technology (~6 min)

**Estimated study time:** ~8 minutes for Bommasani et al., ~12 minutes for Lewis et al., and ~6 minutes for the video.

**Chapter connection:** Begin with Section 2.1, “Language,” in Bommasani et al. Then use the abstract and Sections 1–2 of Lewis et al. to see how a generator and a retrieval index work together. Use the video to check your understanding of that architecture.

---

### Overview

A model learns patterns in its weights during training. From the weights alone, you generally cannot trace an answer to a particular training document. Lewis et al. pair a generator with a searchable index of passages. As you read, track what each contributes to the answer. This distinction will help you decide which documents to index, how to split them and what to retrieve.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Parametric memory** | Knowledge learned in the model’s weights. Updating it requires changing those weights. |
| **Non-parametric memory** | Knowledge stored in an external index or database; retrievable at inference time, updatable without model retraining, attributable to specific source documents |
| **Foundation model** | A large model trained on broad data that can be adapted to a wide range of downstream tasks (Bommasani et al., 2021) |
| **Training cutoff** | The date beyond which a model's parametric knowledge does not extend; information published after this date is not in the model's weights |
| **Knowledge-intensive NLP task** | A task (question answering, fact verification, document-grounded dialogue) whose correct completion requires access to specific factual knowledge that may not be reliably encoded in parametric memory |
| **Hallucination** | An answer that sounds plausible but is incorrect or lacks support. This can happen even when a system retrieves documents. |
| **RAG** | Retrieval-augmented generation. A retriever finds passages and a generative model uses them as context for its answer. |
| **Retrieval index** | The external data structure (typically a vector store) that stores document representations and supports semantic similarity search at inference time |
| **Inference time** | The moment when a trained model processes an input and generates an output — distinct from training time, when model weights are updated |
| **Grounding** | Constraining a generative model's output to be consistent with and attributable to specific retrieved source documents |

---

### Guiding Questions

**Section A. Apply the readings to a workplace example**

1. Use the generator and passage index in the abstract of Lewis et al. to explain what “encoded in weights” means. Why is it difficult to trace one claim to a training source or update that claim in isolation?

2. Think about a foundation model trained on broad language data, as discussed by Bommasani et al. Which kinds of knowledge are likely to appear frequently in training? Which might it miss? Explain why a capability that emerges at scale still may not cover a particular workplace fact.

3. Choose a setting such as health care, law, finance, or education. Give two examples of specialized or “long-tail” knowledge an agent would need but might not have learned during training.

4. Your organization changes an internal policy. Compare updating the model’s weights with updating the policy in a retrieval index. What work does each approach require?

**Section B — Lewis et al. (2020): Abstract + Sections 1–2**

5. Lewis et al. define RAG formally as a combination of two components. Name both components precisely and describe what each contributes to the system's overall capability.

6. The paper identifies "knowledge-intensive NLP tasks" as the target problem class for RAG. What properties make a task "knowledge-intensive"? Give one example of a task that qualifies and one that does not, with a justification for each.

7. In Lewis et al., what does it mean to use the two kinds of memory jointly? What does the retriever contribute, and what does the generator do with the retrieved passages?

8. The original RAG architecture uses a dense passage retriever (DPR) for the retrieval component. What is the functional role of the retriever in the system, and what property of the query-document relationship does it exploit to find relevant passages?

9. Lewis et al. contrast RAG with parametric-only models and with "retrieve-then-read" pipelines. What distinguishes RAG from a simple retrieve-then-read approach? What does the "augmented generation" component add that simple retrieval does not provide?

**Section C — IBM Technology Video: "What is RAG?"**

10. Identify one idea the video explains accurately and one detail it simplifies. Use the paper to explain whether the simplification changes how a learner would understand RAG.

11. The video uses an analogy to explain RAG to a non-technical audience. Evaluate the analogy: what does it capture well about the parametric/non-parametric distinction, and what does it fail to convey about the engineering complexity of the retrieval component?

---

### Critical Thinking Prompts

- A colleague argues: "Since LLMs will eventually be retrained more frequently, the parametric/non-parametric distinction will become less important." Evaluate this claim using the concepts from Bommasani et al. What categories of knowledge would remain non-parametric even with daily retraining?

- The shift from parametric-only to RAG-augmented generation introduces a new failure mode: retrieval failure (the system retrieves irrelevant or no relevant documents). How does this failure mode differ from hallucination in parametric-only systems? What new evaluation responsibilities does it place on the practitioner?

---

## Reading Guide 2 — Chapter 2: The Six-Stage RAG Pipeline — Architecture, Design Decisions, and Downstream Consequences

**Sources covered:**
- Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *NeurIPS 2020*. *(Re-read: focus on the two-component architecture)*
- Gao, Y., et al. (2023). Retrieval-augmented generation for large language models: A survey. *arXiv:2312.10997*. *(Sections 1–3)*
- LangChain Documentation: Document Loaders, Text Splitters, Vector Stores, Retrievers
- Video 2: "RAG Explained For Beginners" — KodeKloud (~10 min)

**Estimated study time:** ~15 minutes (Gao et al. Sections 1–3) + ~15 minutes (LangChain docs) + ~10 minutes (video)

**Chapter connection:** Read Gao et al. for the three RAG designs. Use the LangChain documentation and the table in question 10 to trace how data move through the course’s document pipeline.

---

### Overview

Gao et al. distinguish Naive, Advanced, and Modular RAG. The course diagram expands a document-based pipeline into six stages so you can identify which component to inspect when a search or answer goes wrong.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Document ingestion** | Stage 1: Loading raw source documents into the pipeline using a document loader (e.g., PyPDFLoader); output is a list of Document objects with content and metadata |
| **Text splitting (chunking)** | Stage 2: Dividing loaded documents into smaller units (chunks) suitable for embedding and retrieval; output is a list of smaller Document objects |
| **Embedding generation** | Stage 3: Converting text chunks into dense numerical vectors using an embedding model; output is a list of fixed-dimension float vectors |
| **Vector indexing** | Stage 4: Storing chunk embeddings in a searchable vector database (e.g., Chroma, FAISS); enables fast semantic similarity search at retrieval time |
| **Retrieval** | Stage 5: Given a query embedding, finding the k most similar chunk embeddings in the vector store; output is a list of k retrieved Document chunks |
| **Augmented generation** | Stage 6: Combining the retrieved chunks with the user query into an augmented prompt and passing it to the LLM; output is a generated answer grounded in the retrieved context |
| **Naive RAG** | The baseline RAG paradigm: sequential, one-pass retrieval and generation with no iterative refinement or query transformation |
| **Advanced RAG** | An extended paradigm adding pre-retrieval (query transformation, routing) and post-retrieval (re-ranking, compression) processing to improve precision |
| **Modular RAG** | The most flexible paradigm: arbitrary composition of specialized retrieval, processing, and generation modules into non-sequential pipelines |
| **chunk_overlap** | The amount of text the splitter aims to repeat at a chunk boundary. The notebook measures it in characters. |

---

### Guiding Questions

**Section A — Gao et al. (2023): Sections 1–3 — RAG Framework and Pipeline**

1. Use the course diagram to list the six stages in order. For each, record its input and output. For example, the text splitter takes loaded Document objects and returns smaller Document objects containing chunks.

2. The survey distinguishes three RAG paradigms: Naive, Advanced, and Modular. What specific limitations of Naive RAG motivated the development of Advanced RAG? Name at least two concrete failure modes of Naive RAG that Advanced RAG addresses.

3. Using the measures introduced in Chapter 5, explain context precision and context recall. When would you prioritize the rank of the most useful passages? When would missing a relevant passage matter more?

4. Why split this collection before embedding it? How might an embedding for a long passage on several topics affect a search for one specific rule?

5. In Modular RAG, a team can replace or recombine components. What does that flexibility cost in design and debugging time? When would it be worth the cost for an organization?

**Section B — LangChain Documentation: Pipeline Components**

6. The LangChain documentation describes PyPDFLoader as a document loader that preserves page-level metadata. Why is metadata preservation at the ingestion stage important for later retrieval optimization (specifically, metadata filtering at Stage 5)?

7. The default recursive character splitter tries blank lines, line breaks, and spaces before splitting within a word. How can this preserve related text? When could it still split a sentence? Give an example of a document that would benefit.

8. Compare an answer with the passages returned by the retriever. How do the corpus and page labels help you check whether a claim is supported?

9. Keep the query and ranking fixed and increase k from 4 to 8. When could the additional passages cover missing information? When could they add irrelevant text? What happens to input length if you send them all to the model?

**Section C — KodeKloud Video: "RAG Explained For Beginners"**

10. After watching the video, complete the table below using the six stages in the course diagram. Use the LangChain documentation to check the component names. Use your own notes or copy the table.

| Stage | Input | Output | LangChain component |
|---|---|---|---|
| 1. | | | |
| 2. | | | |
| 3. | | | |
| 4. | | | |
| 5. | | | |
| 6. | | | |


---

### Critical Thinking Prompts

- Lewis et al.'s original RAG architecture used a single retrieval pass. What does the existence of Advanced RAG's query transformation techniques (e.g., HyDE — Hypothetical Document Embeddings, multi-query retrieval) tell us about the limitations of single-pass retrieval? What specific properties of user queries make them poor inputs for direct embedding-based retrieval?

- The six-stage pipeline treats document ingestion as a one-time offline process and retrieval as an online, per-query process. What organizational workflows would require ingestion to be a continuous, streaming process rather than a batch process? What engineering challenges does continuous ingestion introduce that batch ingestion does not?


----

## Reading Guide 3 — Chapter 3 — Conversational Memory Management

**Assigned:**
* [Python agent short-term memory guide](https://docs.langchain.com/oss/python/langchain/short-term-memory). Follow the checkpointer and thread ID in the chapter example.
* LangChain Documentation `checkpointer` and `middleware` — In LangChain, a `checkpointer` is required when using certain middleware (such as [HumanInTheLoopMiddleware](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop)) because the agent needs a persistent state saver to resume execution after a paused state or an interrupt.
* [Memory Conceptual Guide](https://docs.langchain.com/oss/javascript/concepts/memory) 
* LangChain Tutorials — Lesson 8: [Memory & Context Management](https://langchain-tutorials.com/lessons/langchain-essentials/lesson-8)

**Estimated time:** ~40 minutes

---

### Learning Objectives

By the end of this chapter you should be able to:

1. Explain why LLMs need an explicit memory mechanism for multi-turn conversations.
2. Describe how `RunnableWithMessageHistory` connects a chain to a history store.
3. Compare the four memory patterns (Buffer, Window, Summary, Hybrid) on token cost and fidelity.
4. Select the appropriate memory pattern for a deployment scenario given cost and fidelity constraints.
5. Explain how agent state in `create_agent` extends to multi-agent systems in Module 4.

---

### Core Concepts

#### 1. The Memory Problem

LLMs are stateless: each API call receives only the tokens in the current prompt. Without an explicit memory mechanism, every conversation turn starts from scratch. Memory solves this by deciding *what* prior context to include in the prompt and *how* to represent it.

#### 2. How LangChain Implements Memory

In the chapter’s Python agent, the checkpointer saves state by thread. Optional middleware selects or summarizes the messages used for a model call. Older chain-based examples use a different arrangement:

1. **A prompt template with a history slot** — reserves space where prior messages are inserted.
2. **A chain** (`prompt | llm`) — the processing pipeline.
3. **`RunnableWithMessageHistory` wrapper** — connects the chain to a history store, automatically loading prior messages before each call and saving new messages after.

In this older wrapper, each conversation gets a unique `session_id`, so one chain can serve many concurrent conversations without mixing histories.

#### 3. The Four Memory Patterns

Each pattern trades off token cost against context fidelity:

**Buffer**
- Stores every message verbatim.
- As the transcript grows, each new request carries more history.
- Best for: short conversations that fit the context window and where complete fidelity matters (e.g., medical record review, compliance dialogue).

**Window**
- Keeps only the last *k* turns; drops older messages.
- The window bounds the number of exchanges. Longer messages still cost more tokens.
- Best for: customer support, coding assistants — where recent context matters most and early turns can be dropped.

**Summary**
- Uses an LLM to compress older messages into a running summary; keeps recent messages verbatim.
- A summary reduces the history in later calls. Generating or updating it also uses tokens.
- Risk: *semantic drift* — specific details (names, numbers, exact phrasing) may not survive summarization.
- Best for: extended multi-session discussions where key decisions must persist but exact wording doesn't.

**Hybrid (Summary + Buffer)**
- Rolling summary of older turns + verbatim buffer of recent turns.
- Token cost is low to moderate.
- Best for: long, dense conversations (debugging, iterative drafting) needing both recency and long-range context.
- Check that the summary retains the facts your application needs.

#### 4. Reference Table

| Pattern | Storage | Token Cost | Best Use Case |
|---|---|---|---|
| Buffer | Verbatim transcript | Grows with history | Short sessions, maximum fidelity required |
| Window | Last *k* turns only | Depends on the length of the retained turns | Recent context sufficient, older turns dispensable |
| Summary | LLM-generated summary | Depends on summary length and update frequency | Long sessions, cost-constrained, general context sufficient |
| Hybrid | Summary + recent buffer | Low–moderate | Long dense sessions needing recency + long-range context |

#### 5. Persistent Memory

Buffer, Window, Summary and Hybrid describe what history is available for a response. A separate choice determines what survives a restart. A buffer stored in RAM disappears when the process ends. A summary saved in a persistent database can be loaded again.

#### 6. LangGraph State Schema (Looking Ahead)

In Module 4, a state schema names the data agents share, such as the current task and the critic’s feedback. Each graph node reads the fields it needs and returns updates. You can test the state after a node runs and inspect logged changes to understand a handoff.

---

### Active Reading Tasks

Complete these before proceeding to the quiz.

**Task A — Reconstruct the Reference Table**
Close this guide and reconstruct the four-row pattern table from memory. Check against Section 4. Any cell you cannot fill is a gap to address.

**Task B — Token Cost Sketch**
For Buffer and Summary: sketch the token-count curve (y-axis: tokens in context; x-axis: turn number) for a 20-turn conversation. Assume messages are similar in length. Mark when summarization occurs and explain how the tokens in the next request change.

**Task C — Scenario Classification**
For each scenario, identify the best memory pattern and write a one-sentence justification:
1. A legal assistant that must recall exact clause language from turn 3 in a 7-turn session.
2. A customer support bot handling 10,000 simultaneous sessions of ~15 turns each.
3. A debugging assistant with 40+ turn sessions where the user references decisions from 25 turns ago.
4. A research assistant with daily 10-turn sessions recurring over months. State which details must stay exact and what needs to be saved between sessions.

**Task D. Follow one conversation**

Explain how the checkpointer and thread ID let the agent use an earlier message when answering a follow-up.

---

### Key Terms

| Term | Definition |
|---|---|
| Buffer memory | Pattern storing every message verbatim; linear token growth |
| Window memory | Pattern keeping only the last *k* turns; older context drops out, and cost depends on the retained messages |
| Summary memory | Pattern compressing older turns into an LLM-generated summary; low cost, lossy |
| Hybrid memory | Pattern combining rolling summary of older turns with verbatim recent buffer |
| Semantic drift | Accumulated distortion from lossy summarization — details diverge from what was actually said |
| `RunnableWithMessageHistory` | Earlier chain-based wrapper that loads/saves conversation history automatically per `session_id` |
| `session_id` | Unique identifier for a conversation; enables one chain to serve many concurrent sessions |
| Persistent memory | Memory backed by a database or file store that survives across process restarts |
| LangGraph State Schema | Typed structured state for multi-agent systems; explicit, testable, auditable |
| Cost-quality trade-off | The framework for selecting a memory pattern by weighing fidelity against token cost |

---

*Before proceeding to the Chapter 3 Quiz, verify you can reconstruct the reference table (Task A) and complete Task C without consulting the guide.*

------

---

## Reading Guide 4 — Chapter 4: Retrieval Optimization and Context Window Management

**Sources covered:**
- Gao, Y., et al. (2023). Retrieval-augmented generation for large language models: A survey. *arXiv:2312.10997*. *(Selected passages: §II-B on Advanced RAG, §III-B on indexing, and §IV-A on reranking and compression)*
- LangChain Expression Language (LCEL) Documentation
- Es, S., et al. (2024). RAGAS: Automated evaluation of retrieval augmented generation. *EACL 2024*. *(Background — for optimization feedback loops)*

**Estimated study time:** ~15 minutes (selected Gao et al. passages) + ~15 minutes (LCEL documentation)

**Chapter connection:** Use §II-B for the design, §III-B for chunking, and §IV-A for what happens after retrieval. Apply the six-stage example from Chapter 2 to the design decisions below. Use the LCEL documentation to follow how the notebook passes the question and passages between components.

---

### Overview

A baseline gives you something to compare. When different queries return copies of the same passage, inspect the chunk boundaries and the retrieval method. When the context is too long, check which parts the answer actually needs. Change one setting and compare results on the same questions.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Fixed-size chunking** | Splitting documents into chunks of a specified character or token count, regardless of semantic boundaries; simple but may fragment logical units |
| **Semantic chunking** | Splitting documents at natural semantic boundaries (paragraphs, sections, sentences) to preserve coherent units of meaning |
| **Hierarchical chunking** | Maintaining multiple chunk granularities (e.g., parent document + child sentence chunks) and using the child chunks for retrieval while injecting the parent for generation context |
| **Similarity search** | Retrieval by selecting the k chunks whose embeddings have the highest cosine similarity to the query embedding; may return redundant chunks from near-duplicate content |
| **Maximum Marginal Relevance (MMR)** | A retrieval method that balances relevance to the query with diversity among retrieved chunks, reducing redundancy when the corpus contains near-duplicate content |
| **lambda_mult** | Balances query relevance and diversity. Lower values give less weight to similarity to the query when selecting additional MMR results. |
| **Metadata filtering** | A pre-retrieval filter applied to the vector store that restricts retrieval to documents matching specified metadata criteria (e.g., source document, date range, document category) |
| **Re-ranking** | Scores and reorders passages already retrieved. It cannot recover a passage outside the candidate set. |
| **Context compression (LLMLingua)** | Shortens the context sent to the generator. Compression adds processing time and can remove useful evidence. |
| **Single-variable experimentation** | A scientific control principle: changing one pipeline parameter at a time while holding all others constant, enabling the attribution of performance changes to specific design decisions |
| **Cross-encoder** | Scores the query and each candidate together. Compare its ranking with the initial retrieval order and measure the added time. |

---

### Guiding Questions

**Section A. Apply the survey and course pipeline to retrieval decisions**

1. Give an example of an optimization before, during and after retrieval. Where in the course pipeline would each act?

2. The survey describes hierarchical chunking as a strategy for preserving semantic coherence while enabling fine-grained retrieval. Explain the "small-to-retrieve, large-to-read" pattern: what is retrieved, what is injected into the generation context, and why does this separation improve generation quality?

3. When is an MMR comparison worth running? Explain how a lower lambda_mult changes the selection of additional passages and how you would check whether their diversity helped.

4. Metadata filtering operates before retrieval (it restricts the search space), while re-ranking operates after retrieval (it reorders the results). What is the key advantage of pre-retrieval filtering over post-retrieval re-ranking in terms of computational cost? What does post-retrieval re-ranking provide that metadata filtering cannot?

5. LLMLingua can reduce the length of the generation prompt. What would you measure to decide whether the input-token savings outweigh compression time and any loss of answer quality?

**Section B. LCEL introduction and the runnable chain in notebook cell 27**

6. What does wrapping a retriever as an agent tool allow that a fixed retrieve-then-generate sequence does not?

7. The LCEL documentation describes `RunnablePassthrough` and `RunnableParallel` as composition primitives. What do these primitives allow a practitioner to do with the retrieved context before it is passed to the generation step? Give one concrete optimization use case for each.

8. Why must each run use the same questions and scoring procedure? Explain what changing the questions would do to the comparison. Record each of the four scores separately for the three required runs and the optional fourth if you try it.

---

### Critical Thinking Prompts

- Which pipeline change would you test first for a collection of long policies with short exceptions? Justify your choice with a specific feature of the collection or a retrieved passage.

- Choose a retrieval score to monitor as the collection grows. What change in the score would prompt investigation? Inspect the same queries for duplicated passages and missing evidence before adjusting MMR.

---

## Reading Guide 5 — Chapter 5: RAGAS Evaluation — From Subjective Impression to Structured, Reproducible Diagnosis

**Sources covered:**
- Es, S., James, J., Anke, L. E., & Schockaert, S. (2024). RAGAS: Automated evaluation of retrieval augmented generation. *EACL 2024*. *(Abstract + Sections 1–3)*
- Gao, Y., et al. (2023). *(Background context on RAG failure modes)*

**Estimated study time:** ~20 minutes (Es et al. full paper preview) + ~10 minutes (Gao et al. failure modes cross-reference)

**Chapter connection:** RAGAS is the evaluation framework applied in Chapter 5 and the feedback mechanism that validates the optimization experiments in the Hands-On Project. Read the paper before the lab, not concurrently — understanding what each metric measures enables you to interpret your lab results analytically rather than descriptively.

---

### Overview

Es et al. describe faithfulness, answer relevance and context relevance. The course also uses two library measures of retrieval: context precision and context recall. Use the scores to decide which questions, passages and answers to inspect.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Faithfulness** | RAGAS metric measuring whether all claims in the generated answer are supported by the retrieved context; specifically targets hallucination (generation that contradicts or goes beyond the retrieved evidence) |
| **Answer relevance** | RAGAS metric measuring whether the generated answer directly addresses the user's question; targets generation failures where the answer is factually grounded but non-responsive to what was asked |
| **Context precision** | Rank-sensitive measure of where useful passages appear in the retrieval results. |
| **Context recall** | Fraction of the reference answer’s information supported by the retrieved context, in this exercise. |
| **LLM-as-judge** | The evaluation approach used by RAGAS: a capable LLM evaluates the quality of another LLM's output by scoring it against defined criteria — enabling automated, scalable evaluation without human annotators |
| **Reference answer** | A ground-truth answer to a query, required for computing context recall; produced by human annotation or by an oracle system |
| **Hallucination** | A generated claim not supported by the retrieved context — the failure mode most directly measured by the faithfulness metric |
| **Retrieval failure** | A class of RAG failure where the retrieval stage fails to surface relevant documents, leading to a generation that cannot be grounded in evidence — diagnosed by low context recall |
| **Context overflow** | A failure mode where the retrieved context is so large that it exceeds the LLM's context window or dilutes the relevant information with irrelevant content — diagnosed by low context precision |
| **Diagnostic signature** | The specific pattern of RAGAS metric scores that identifies a particular failure mode; e.g., low faithfulness + high context recall = generation failure (the LLM ignored the retrieved evidence) |

---

### Guiding Questions

**Section A. Questions 1–3 use Es et al., abstract and Sections 1–3. For questions 4–5 use the library definitions of [context precision](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/) and [context recall](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/).**

1. Es et al. identify the primary motivation for RAGAS as the inadequacy of human-judgment-based evaluation for RAG systems. What two properties of RAG evaluation make human judgment specifically inadequate — properties that do not apply equally to evaluating a simple text classification model?

2. The faithfulness metric measures whether all claims in the generated answer are entailed by the retrieved context. What is the mathematical formulation of this metric? Specifically, how does RAGAS operationalize "entailment" in a way that enables automated scoring without human annotators?

3. Answer relevance measures whether the answer addresses the user's question. How does RAGAS quantify this — what is the scoring mechanism? A generated answer can score high on faithfulness (all claims grounded in retrieved context) and low on answer relevance simultaneously. Construct a concrete example of this failure pattern.

4. If the only useful passage ranks fifth, what would moving it to first change about context precision? Which retrieval or reranking setting could you test?

5. A reference answer lists the expected facts for a test question. Why compare those facts with the retrieved passages to measure recall? How does this differ from checking faithfulness?

**Section B — Failure Mode Diagnosis**

6. For each profile below, name the evidence you would inspect first and one change you would test if it supports your diagnosis.
   - Low faithfulness + high context recall → first evidence to inspect: ____ → change to test: ____
   - Low context recall + high faithfulness → first evidence to inspect: ____ → change to test: ____
   - Low context precision + low faithfulness → first evidence to inspect: ____ → change to test: ____

7. A RAG system produces the following RAGAS scores: faithfulness = 0.92, answer relevance = 0.88, context precision = 0.45, context recall = 0.87. Which part would you inspect first? For one question, identify a passage or answer claim that would support your diagnosis. What evidence would make you reconsider? Propose one change and predict which metric it could affect.

8. A different RAG system scores: faithfulness = 0.61, answer relevance = 0.85, context precision = 0.89, context recall = 0.43. Which part would you inspect first? For one question, identify a passage or answer claim that would support your diagnosis. What evidence would make you reconsider? Propose one change and predict which metric it could affect.

9. A team runs evaluations when its system changes. Which pipeline change would you evaluate before release? Which change to the document collection could affect answers even if the software stays the same?

---

### Critical Thinking Prompts

- RAGAS uses an LLM as a judge to evaluate another LLM's outputs. What is the fundamental limitation of this approach? Under what conditions might the judge LLM systematically fail to detect faithfulness violations — and what does this imply about the choice of judge model relative to the generation model?

- The chapter lesson states that RAGAS enables "rapid, reproducible, and actionable evaluation that can be integrated into a CI/CD pipeline." For a RAG system serving a high-stakes domain (medical literature, legal research), is automated RAGAS evaluation sufficient for production monitoring, or does it need to be supplemented by human evaluation? If supplemented, which failure modes most require human judgment?

---
---

# Module 3.2 Chapter Quizzes
## Total Recall: Memory Architectures and Retrieval-Augmented Generation

Submit your answers in D2L Brightspace. Your instructor controls when feedback is released.

Each quiz has **5 questions**. Two attempts are permitted; your best score is retained. 

---

## Chapter 1 Quiz — Parametric vs. Non-Parametric Memory

*Based on Reading Guide 1: Lewis et al. (2020), Bommasani et al. (2021), IBM Technology Video*

---

**Question 1.** Why can updating one factual claim in a model’s parametric memory affect its answers to other questions?

A. A fact can depend on many learned weights, and changing those weights can affect other answers.

B. Access to a model’s proprietary storage format determines whether an individual fact can be changed.

C. Encryption of training examples prevents developers from changing the corresponding facts after training.

D. Changing a fact requires the original training dataset so the matching example can be replaced.

---

**Question 2.** A legal research assistant uses the architecture described by Lewis et al. (2020). Which question requires a fact that was unavailable during training?

A. What did a widely reported 2019 Supreme Court decision in the training materials establish?

B. What did a district court decide after the training cutoff in a ruling held by the firm?

C. What conclusion follows from two premises about a contract when the user supplies both premises?

D. How does a familiar contract principle apply to an example described in the training materials?

---

**Question 3.** Which pair of components did Lewis et al. (2020) combine in their RAG architecture?

A. An extractive model selects an answer span and a retriever chooses documents for it to read.

B. A fine-tuned generator produces answers and a keyword search engine matches query terms to documents.

C. A parametric model generates answers and a dense retriever selects passages from an external index.

D. A language model generates answers and a fine-tuning dataset supplies additional examples during training.

---

**Question 4.** A hospital plans to rely on a model’s medical training to answer questions about medication dosing. Which concern specifically calls for access to records beyond that training?

A. The model could produce an incorrect answer, so retrieving a relevant clinical passage would add no value.

B. Medical facts in the model expire on a fixed schedule, so the hospital must retrain it every quarter.


C. The hospital needs a licensing policy that defines when clinical staff can rely on a model’s advice.

D. An answer may depend on the hospital’s current formulary, updated protocols or a contraindication in the patient’s record.

---

**Question 5.** The IBM video describes grounding an answer in retrieved documents. How does that work in the architecture described by Lewis et al., and why is it useful?

A. The model checks each claim against current websites before answering, so readers can rely on live verification.

B. The system adds document summaries to the model’s parametric memory, so future answers use the updated facts.

C. The model uses retrieved passages as context, so readers can check whether those passages support the answer.

D. The system updates the model’s weights with the retrieved text, so later answers retain the verified information.

---

## Chapter 2 Quiz — The Six-Stage RAG Pipeline

*Based on Reading Guide 2: Gao et al. (2023), Lewis et al. (2020), LangChain Documentation, KodeKloud Video*

---

**Question 1.** A search returns material on the right topic but misses a particular policy exception. You confirm the exception is in the loaded text. With the same embedding model and retriever, indexing individual policy sections brings it into the top results. Which stage would you investigate first?

A. Document ingestion. Check whether the loader skipped the page with the exception.

B. Text splitting. Check whether grouping several topics in one chunk obscured the specific exception.

C. Embedding generation. Check whether the model recognizes the policy vocabulary in the query.

D. Augmented generation. Check whether the model overlooked a passage already included in its prompt.

---

**Question 2.** Gao et al. (2023) distinguish Naive RAG, Advanced RAG, and Modular RAG as three evolutionary paradigms. Which statement correctly identifies a specific limitation of Naive RAG that Advanced RAG addresses?

A. Naive RAG searches with the original query. Advanced RAG can rewrite it before searching to better match the wording used in the collection.

B. Naive RAG cannot handle PDF documents as a source format; Advanced RAG introduces PDF parsing capabilities through specialized document loaders.

C. Naive RAG cannot use LLMs for generation — it uses a separate extractive QA component, which Advanced RAG replaces with a generative model.

D. Naive RAG is limited to a single vector store backend; Advanced RAG enables multi-source retrieval across heterogeneous databases, including relational databases and knowledge graphs.

---

**Question 3.** In this pipeline, chunk_overlap sets a target for how many characters adjacent chunks share. What problem can overlap address, and what cost can it add?

A. Repeating some boundary text can keep parts of a rule together. The repeated text can increase embedding work and index storage.

B. Chunk overlap ensures that every chunk has the same semantic density, preventing some chunks from containing only low-information content like headers and whitespace; the trade-off is that overlap increases the average chunk size.

C. Chunk overlap prevents the embedding model from processing identical text twice, reducing computational cost; the trade-off is that overlapping chunks may have slightly different embeddings for the same content, introducing retrieval inconsistency.

D. Chunk overlap allows the retriever to return overlapping chunks as a single merged context block, reducing the total number of retrieval calls needed; the trade-off is increased latency per retrieval operation.

---

**Question 4.** An agent uses a retriever as a tool. The relevant passage appears among the returned results. The final answer adds a claim that none of those passages support, even by paraphrase. Which failure does the evidence establish?

A. A context precision failure — too many irrelevant passages were retrieved, diluting the relevant context and causing the model to ignore the passages entirely.

B. A retrieval failure — the relevant passages were not retrieved, so the model had no basis for the claim.

C. A document ingestion failure — the document containing the relevant information was not loaded into the vector store, making retrieval of that information impossible.

D. A faithfulness failure. The answer adds an unsupported claim even though the relevant passage was available to the model.

---

**Question 5.** Context precision and context recall (Chapter 5) are the two main retrieval quality dimensions. An organization is building a RAG system for medical literature review, where completeness (not missing any relevant study) is more important than precision (avoiding irrelevant studies). Which configuration change most directly optimizes for this priority, and what is the trade-off?

A. Reduce chunk_overlap from 25 to 0; this improves context recall because non-overlapping chunks cover more unique content per retrieval operation, while precision is maintained because each chunk is a distinct semantic unit.

B. Switch from similarity search to MMR retrieval; this improves context recall by retrieving more diverse chunks, and context precision is unaffected because MMR's diversity criterion does not affect relevance scoring.

C. Increase k from 4 to 8. Additional passages may cover a missed study, but passing them all onward uses input space and can add irrelevant material.

D. Increase chunk_size from 256 to 512 characters; this improves context recall because larger chunks contain more information per retrieval unit, but reduces precision because each chunk may contain topically mixed content.


---

## Chapter 3 Quiz - Conversational Memory Management

---

### Question 1

A clinical documentation agent must preserve exact wording from the start of an 8–10 turn encounter, including drug names, dosages, and contraindications. The full transcript fits in the model’s input window. Which pattern keeps the evidence available for verification?

**A.** Summary — compresses older turns to save tokens while retaining key facts.

**B.** Buffer. Send the complete verbatim transcript of the encounter.

**C.** Hybrid — combines summary with recent buffer, which is the recommended production default.

**D.** Window. Send only the last five turns from each encounter.

---

### Question 2

A coding assistant handles debugging sessions averaging 40+ turns. It needs decisions made 20–30 turns ago and exact code output from several recent exchanges. Token cost must remain manageable. Which pattern best fits?

**A.** Hybrid — rolling summary of older turns + verbatim buffer of recent turns.

**B.** Window (k=5) — keeps the most recent context, which is what matters for debugging.

**C.** Buffer — ensures nothing is lost across the full session.

**D.** Summary. Compress the older discussion and retain only the latest exchange verbatim.

---

### Question 3

A conversational agent is built with `create_agent`. Which statement correctly describes the roles of the **checkpointer** and **middleware** in the agent's memory?

**A.** The checkpointer and middleware are LangGraph components that are needed only when several agents share a state; a single agent keeps its history without either of them.

**B.** The checkpointer compresses older messages into a summary before each model call, and middleware stores the conversation in a database.

**C.** The checkpointer saves state for each thread. Optional middleware can trim or summarize the history used in a model call.

**D.** The checkpointer is required for the agent to call tools, and middleware is required for the agent to remember messages from earlier turns.

---

### Question 4

A student claims: "Window memory is strictly worse than Hybrid memory because Hybrid includes a buffer for recent turns and also preserves older context via summary." What is the flaw in this reasoning?

**A.** Hybrid memory requires two LLM calls per turn (one for summary, one for generation), making it twice as expensive as Window in all cases.

**B.** Window memory actually preserves older context through compression, making it equivalent to Hybrid.

**C.** The claim is correct — Hybrid is always preferred over Window in production systems.

**D.** A window can be sufficient when only recent turns matter. Summarizing older turns would add work.

---

### Question 5

An agent uses InMemorySaver and separate thread IDs, such as customer-42. The application restarts and earlier conversations are gone. Which change lets new conversations resume after a future restart while keeping them separate?

**A.** Increase the window size *k* in the Window memory middleware so more messages are kept.

**B.** Use a database-backed checkpointer and reuse each conversation’s own thread ID.

**C.** Add summarization middleware so that older messages are summarized and kept.

**D.** Use one shared `thread_id` for all users so that the history is never lost.

---

## Chapter 4 Quiz — Retrieval Optimization and Context Window Management

**Question 1.** A short paragraph in a medical reference contains an indication and its dosing instructions. Inspecting the indexed text shows that fixed-size splitting cut the paragraph in two. Only the first chunk was retrieved. Which change directly addresses the observed boundary?

A. Increase the overlap so that every possible dosing paragraph will always appear intact in a single chunk.

B. Reduce chunk_size from 512 to 256 characters so that each chunk is more atomically focused, reducing the probability that irrelevant content dilutes the relevant dosing information.

C. Use recursive splitting that tries paragraph boundaries first, and check that short paragraphs like this one stay intact.

D. Increase k from 4 to 8 to retrieve more candidate chunks, increasing the probability that the dosing information is present somewhere in the retrieved set.

---

**Question 2.** A RAG system is built on a corpus of 5,000 corporate policy documents, many of which share standard boilerplate language (e.g., the same legal disclaimer appears in 800 documents). A practitioner configures the retriever with similarity search (k=4) and observes that all four retrieved chunks frequently contain the same legal disclaimer in response to policy-related queries. Which retrieval method change most directly addresses this failure, and what parameter controls the key trade-off?

A. Switch to metadata-filtered retrieval and filter by document category to exclude legal disclaimer documents; the key trade-off is that queries genuinely about the legal disclaimers will return no results.

B. Increase k from 4 to 8 to retrieve more chunks, which statistically increases the probability of retrieving diverse content alongside the boilerplate; no additional parameter tuning is required.

C. Switch to re-ranking with a cross-encoder, which scores each retrieved chunk on its unique informational contribution and penalizes chunks with near-identical content to already-selected chunks.

D. Try MMR. A lower lambda_mult gives diversity more weight when selecting additional passages from the candidate set.

---

**Question 3.** A student compares a baseline with a run that changes both chunk size and retrieval method. A RAGAS score improves. What can the student conclude?

A. Combining settings shows that a software error is the most likely reason the score changed.

B. The configurations scored differently. This comparison cannot isolate either setting’s effect or their interaction.

C. The improvement shows that the number of experimental runs matters more than which settings were changed.

D. The new settings cannot have run together because LangChain accepts changes to only one parameter per run.

---

**Question 4.** Compressing retrieved context takes extra processing but may reduce the tokens sent to the generator. Which workload is the strongest candidate for a trial?

A. A RAG system with small (256-token) chunks and a low-context LLM backbone (4K context window), where each retrieved chunk contains primarily relevant content and compression would remove most of the useful information.

B. The compressed version already exceeds a strict response-time target in measurements on representative requests.

C. A RAG system using MMR retrieval, where the retrieved chunks are already maximally diverse and contain minimal redundant content, making compression redundant.

D. Long technical chunks contain only a few sentences relevant to each query. Generation charges depend on input length.

---

**Question 5.** A practitioner filling in the "average input tokens per query" column of the Experiment Log finds that the retrieved context block (k = 4 chunks) accounts for 68% of the input tokens in each query. They propose reducing k from 4 to 2 as a token-reduction strategy. What check should be completed before adopting this change?

A. Compare actual input-token counts and all four RAGAS scores at k=4 and k=2 on the same questions. Inspect context recall and faithfulness closely.

B. A check that the embedding model produces embeddings of consistent quality for both 4-chunk and 2-chunk retrieved sets, since different retrieval depths may produce embeddings with different semantic coherence.

C. A comparison of API response latency at k=4 vs. k=2, to verify that the token reduction produces a measurable latency improvement that justifies the change.

D. A check that the vector store contains at least 2 chunks for every query in the test set — otherwise k=2 would return empty results.

---

## Chapter 5 Quiz — RAGAS Evaluation: Structured, Reproducible Diagnosis

*Based on Reading Guide 5: Es et al. (2024), Gao et al. (2023)*

---

**Question 1.** Es et al. (2024) define the faithfulness metric as measuring whether all claims in the generated answer are supported by the retrieved context. A RAG system produces the following output for a query about a drug's approved indication:

*Retrieved context:* "Drug X is approved by the FDA for the treatment of moderate-to-severe plaque psoriasis in adults."

*Generated answer:* "Drug X is approved for the treatment of moderate-to-severe plaque psoriasis in adults and has shown promising results in clinical trials for rheumatoid arthritis."

Which statement correctly identifies the faithfulness violation and its diagnostic implication?

A. The answer should lose faithfulness credit whenever it leaves out a detail a reference answer would have included.

B. The passage supports the approved indication. It gives no evidence for the trial finding, so that added claim lowers faithfulness.

C. There is no faithfulness violation — the generated answer accurately describes Drug X's FDA approval, and adding information about clinical trials is an appropriate use of the model's parametric knowledge.

D. There is a faithfulness violation, but it is minor — adding clinical trial information is a beneficial enhancement that improves answer quality. The faithfulness metric should not penalize factually accurate additions from parametric memory.

---

**Question 2.** A system scores 0.91 for faithfulness, 0.89 for answer relevance, 0.38 for context precision and 0.84 for context recall. Which observation would you investigate first?

A. Replace half the collection because the context precision score measures the fraction of all indexed documents that are useful.

B. Inspect the answers for hallucinations first because low context precision establishes that the generator invented claims.

C. Inspect the generator temperature first because high faithfulness shows that the model is ignoring useful facts.

D. Inspect the order of the retrieved passages. Useful evidence may rank below less useful material.

---

**Question 3.** Suppose a team uses the same model to write answers and judge their faithfulness against retrieved passages. Which risk should the team check for?

A. The judge model is slower than a human reviewer, so evaluation cannot be repeated after every pipeline change.

B. The judge model has a smaller context window than the generator, so it truncates the retrieved context and misses violations in the truncated portion.

C. The judge may accept a plausible claim for the same reason the generator produced it, even when the passage does not support it.

D. The judge model is run at a higher temperature than the generator, so its scores vary randomly between runs.

---

**Question 4.** A system scores 0.58 for faithfulness, 0.86 for answer relevance, 0.87 for context precision and 0.39 for context recall. Which investigation would best guide the next change?

A. Priority 1: Improve context recall by reducing chunk_size from 512 to 256 — smaller chunks cover more of the corpus per retrieval operation, improving recall coverage. Priority 2: Faithfulness will improve automatically once recall improves.

B. Priority 1: Improve answer relevance by refining the system prompt to instruct the LLM to address the user's question more directly. Priority 2: Address faithfulness by switching to a smaller, less creative LLM.

C. Find missing reference facts, inspect retrieval for those questions and check which answer claims remain unsupported after retrieval improves.

D. Focus first on passage order, then apply a cross-encoder as a fact checker for the generated answer.

---

**Question 5.** A team evaluates a RAG system over a corporate knowledge base and monitors it between releases. Which event changes the available evidence and most directly warrants another evaluation?

A. Revised policy documents enter the search index.

B. A developer proposes a change to the system prompt.

C. The LLM provider announces a new, more capable model version.

D. User session volume increases by 30% in a week.

---

*Created: 09/30/2026 (C. Lizárraga)




