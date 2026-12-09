Use this recap to connect a design choice with what you can check in the output. The [chapter lessons](Module-3:-Foundational-Concepts) include the chunking comparison in Chapter 4 and the four evaluation metrics in Chapter 5.

## Primary Classes of Memory

**Parametric memory** is knowledge a model learns in its weights during training. Your department’s latest policy may never have appeared in that training data.

**Non-parametric memory** lets a system look up information when someone asks a question. The source might be a database, an API, or a collection of documents. For example, a retrieval-augmented generation (RAG) system can give the model a passage from the department’s policy without retraining it. Check the policy date and compare the answer with the passage.

## RAG Pipeline

1. **Document ingestion.** Choose and load the source documents. A policy the collection omits cannot appear in the retrieved passages.
2. **Text splitting.** Choose the chunking method, size, and overlap. Splitting a rule from its exception can leave the model with half the information it needs. Too much overlap can fill the context window with repeated text.
3. **Embedding generation.** Use an embedding model, such as OpenAI’s ada-002 or a Sentence Transformers model, to represent chunks as vectors. The model you choose affects which passages appear similar to a question.
4. **Vector store indexing.** Index the vectors for search. Options include FAISS, Chroma, and Pinecone. Consider how quickly the index must respond, how large the collection may grow, and how you will connect it to the application.
5. **Similarity retrieval.** Choose how to select passages. Similarity search favors close matches. Maximum marginal relevance (MMR) also considers diversity. A metadata filter can restrict which sources qualify, and re-ranking can change the order of candidates. Inspect whether the passages include the evidence needed to answer.
6. **Augmented generation.** Give the model the question and the selected passages. Decide how to arrange them in the prompt and whether to compress them to fit. Compare the answer with the passages to see whether the model used them accurately.

## RAGAS

**Faithfulness** estimates the share of claims in an answer that the retrieved passages support. When a claim appears unsupported, read it alongside the passages the model received. Even a fully supported answer can draw on an outdated document.

## Choosing a text-splitting strategy

* **Fixed-size splitting** caps each chunk at a set size. It is simple, but the boundary can fall in the middle of a rule.
* **Recursive splitting** tries boundaries such as paragraphs and sentences before making a finer split to meet the size limit. For either method, check whether the splitter counts characters or tokens. The question, instructions, and other retrieved passages also take up space in the model’s context window.
* **Sentence-window splitting** lets you search for a specific sentence and then give the model the surrounding sentences for context.
* **Semantic splitting** looks for changes in meaning to keep related ideas together. This can help with complex documents whose topics do not follow consistent headings.

***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/10/2026 (C. Lizárraga)

