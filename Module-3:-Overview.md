## Total Recall: Memory Architectures and Retrieval-Augmented Generation

**Time:** 8 hours

<!-- <p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/AI_Agent_Memory_Integration.png" width=900> -->

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Parametric_vs._Non-Parametric_AI_Memory.png" alt="Diagram comparing the model’s trained weights with an external search index. The table below explains the comparison." width=900>

The figure compares two places an agent can get information. An external index reflects the documents added to it. Even when it contains the current policy, check which passage the agent retrieved and whether it supports the answer.

| | Parametric memory | Non-parametric memory |
|---|---|---|
| Where information lives | Training encodes patterns in the model’s weights. | The system can search documents through an external index, such as a vector database, or request a record through an API. |
| Updates and cost | Changing the weights takes more training, such as fine-tuning, and uses computing resources. | A team can update its records and refresh its index without retraining the model. Keeping the index current takes work. |
| Hallucination risk on specialized questions | For rarely asked questions (the *long tail*), the risk can be high when the model relies on its weights alone. The model may know a general travel rule but invent a plausible exception for your department. That invented detail is a *hallucination*. | The system can retrieve your department’s policy if it has access and finds the relevant passage. |
| Source attribution | An answer from the weights alone does not show which training passage supports it. | A citation can point you to the policy and passage. Check its date, then check *grounding*: does the passage actually support the claim? |

***


<p><a href="https://docs.google.com/presentation/d/10N-fLEa_hFvT-3XbgYEpCg24EEENLsOCfVAEq66BfD8/edit?usp=sharing">Open the Module 3 presentation slides<br><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Module3_Intro.png" alt="" width="600"></a></p>

***

## a. Introduction (~2 min)

In Module 2, your agent looked up information in a packet of practice records. Now imagine asking it about your department’s travel policy. Where would it find the policy if only staff can access it? If you then asked, “Does that policy cover student travel?” how would it know which policy you meant?

A model’s *knowledge cutoff* tells you how recent its training information is. Check the provider’s documentation for the date. If your department changed its policy yesterday, an agent with access to the revised document can look up the change.

In this module, you’ll learn how to design, build, and evaluate a retrieval-augmented generation (RAG) pipeline. It finds relevant passages and gives them to the model to use in its answer. You’ll also see how conversational memory lets the agent refer back to the policy when you ask a follow-up question.

## b. Topics Covered (~2 min)
* **Parametric and non-parametric memory.** Compare what a model learns during training with the information a system can look up when it answers a question.
* **Six-stage RAG pipeline.** Follow a document through ingestion, text splitting, embedding, vector indexing, retrieval, and augmented generation.
* **LangChain conversational memory.** Compare four ways to manage conversation history. How much detail does each retain, and how much text must the model process?
* **Retrieval optimization.** Explore chunking strategies, retrieval methods, metadata filtering, and context compression.
* **RAGAS evaluation.** Use four scores to investigate what the system retrieved, whether the answer addresses the question, and whether the passages support its claims.

## c. Learning Objectives (~2 min)

1. Differentiate parametric and non-parametric memory in LLM systems.
2. Explain the stages of a Retrieval-Augmented Generation (RAG) pipeline.
3. Compare ways to implement conversational memory in LangChain. Consider the use case, which details each approach keeps, and its token cost.
4. Implement an end-to-end RAG pipeline using LangChain.
5. Configure a conversational agent with persistent memory.
6. Evaluate RAG system failures and recommend remediation strategies.

## d. Module 3 Checklist (~2 min)

| Chapter | Type | Time | Learning objectives | Deliverable |
| :--: | :-- | :-- | :-- | :-- |
| **1** | Parametric vs. Non-Parametric Memory | 0.75 hr | 1 | Chapter 1 Quiz |
| **2** | The Six-Stage RAG Pipeline | 0.75 hr | 2 | Chapter 2 Quiz |
| **3** | Conversational Memory Management | 0.75 hr | 3, 5 | Chapter 3 Quiz |
| **4** | Retrieval Optimization and Context Window Management | 0.5 hr | 4 | Chapter 4 Quiz |
| **5** | RAGAS Evaluation | 0.5 hr | 6 | Chapter 5 Quiz |
| **Self-Check** | Self-Check Prompts | 0.5 hr | 1–6 | Not submitted |
| **Lab** | Guided Lab: RAG Agent with Memory | 2.0 hrs | 4, 5 | Colab notebook (Steps 1–5) |
| **Project** | Retrieval Optimization Experiment | 1.75 hrs | 4, 6 | Same notebook: Experiment Log + RAGAS interpretation |
| **Discussion** | RAG Corpus Design for Your Domain | 0.5 hr | 2, 4 | Discussion Post + 1 Peer Reply |
| | **Total** | **8.0 hrs** | | |

## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| The five chapter quizzes make up 100% of the module grade. Each quiz counts for 20%. |
| For the certificate, submit one Colab notebook covering the guided lab and project through the course assignment. |
| For the certificate, post in the discussion forum and reply to at least one classmate. The discussion counts for completion. In your reply, explain a retrieval risk or suggest an alternative and explain its trade-off. |


***

Created: 05/09/2026 (C. Lizarraga) <br>
Updated: 09/30/2026 (C. Lizárraga)
