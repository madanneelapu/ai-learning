# RAG (Retrieval-Augmented Generation) — Quick Notes

## 1. What is RAG?
RAG combines **information retrieval and LLM generation**. It retrieves relevant information from external documents and provides it to an LLM to generate context-aware answers.

**Benefits:** Domain-specific knowledge, fewer unsupported answers, and source citations.

## 2. RAG Workflow

**Indexing phase:**
1. Extract text from documents.
2. Split text into chunks.
3. Convert chunks into embeddings.
4. Store vectors, text, and metadata.

**Query phase:**
1. Receive the user's question.
2. Retrieve relevant chunks.
3. Add retrieved content to the prompt.
4. Generate an answer using the LLM.

## 3. Large Language Model (LLM)
An LLM generates text by predicting tokens based on its training and input context.

- **Prompt:** Instructions and input provided to the model.
- **Context:** Information available during generation.
- **Inference:** Generating output from a trained model.
- **Hallucination:** Generating false or unsupported information.

## 4. Embeddings
Embeddings represent text as numerical vectors that capture semantic relationships.

**Purpose:** Enable searching by meaning rather than exact keyword matches.

## 5. Vector Database
Stores embeddings, document text, and metadata for efficient similarity search.

- **Dimensions:** Number of values in a vector.
- **Vector index:** Speeds up similarity search.
- **Metadata:** Information such as source filename and page number.

## 6. Semantic Search
Finds passages related to a query based on meaning.

- **Cosine similarity:** Measures the directional similarity between vectors.
- **Cosine distance:** Measures their dissimilarity.
- Lower cosine distance generally indicates greater similarity.

## 7. Chunking
Splits large documents into smaller passages for retrieval.

- **Small chunks:** May lose context.
- **Large chunks:** May include irrelevant information.
- **Overlapping chunks:** Help preserve context across boundaries.

## 8. Top-K Retrieval
Top-K specifies how many relevant chunks to retrieve.

- Low K: May miss useful information.
- High K: May introduce irrelevant context and increase costs.

## 9. Prompt Augmentation
Combines the user's question, retrieved passages, and instructions into the LLM prompt.

Instructions should encourage evidence-based answers, citations, and acknowledgment of insufficient information.

## 10. Grounding and Hallucinations
**Grounding** means basing answers on retrieved evidence.

RAG can reduce hallucinations but cannot eliminate them. Poor retrieval, incomplete sources, or incorrect interpretation can still produce inaccurate answers.

## 11. RAG vs. Fine-Tuning

| RAG | Fine-tuning |
|---|---|
| Retrieves external knowledge at query time | Adjusts model parameters through additional training |
| Updates knowledge by updating indexed documents | Behavioral changes may require further training |
| Provides evidence in the prompt | Adapts behavior, style, or task performance |

## 12. RAG Evaluation
- **Precision:** How many retrieved passages are relevant?
- **Recall:** How much relevant evidence was retrieved?
- **Faithfulness:** Are answers supported by context?
- **Answer relevance:** Does the answer address the question?
- **Citation accuracy:** Do sources support the claims?

## Key Takeaway

**RAG = Retrieve relevant information + Augment the prompt + Generate an evidence-grounded answer.**

The quality of a RAG system depends on effective retrieval, useful context, and accurate generation.
