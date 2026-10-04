# Short Notes: Chunking Strategies in RAG

## 1. What is chunking?

Chunking is the process of splitting large documents into smaller pieces before generating embeddings and storing them in a vector database.

Purpose: Improve retrieval relevance, preserve useful context, reduce token usage, and help the LLM generate accurate answers.

## 2. Common chunking strategies

| Strategy                    | Description                                                                                        | Best suited for                                     |
| --------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Fixed-size                  | Splits text into chunks of a predefined character or token size.                                   | Simple RAG applications                             |
| Recursive                   | Splits using progressively smaller separators, such as sections, paragraphs, sentences, and words. | General documents and PDFs                          |
| Structure-aware             | Splits using document structure, such as headings, sections, lists, and paragraphs.                | Technical documentation and manuals                 |
| Semantic                    | Splits when the meaning or topic changes, often using embeddings.                                  | Long documents with multiple topics                 |
| Parent-child (hierarchical) | Retrieves small chunks but can supply a larger parent section as context.                          | Complex questions and enterprise RAG                |
| Overlapping                 | Shares some text between consecutive chunks to reduce context loss at boundaries.                  | Fixed-size and recursive chunking                   |
| Sentence-based              | Groups complete sentences into chunks.                                                             | FAQs and conversational content                     |
| Code-aware                  | Splits source code by functions, methods, classes, or modules.                                     | Code assistants                                     |
| Layout-aware                | Preserves relationships among headings, tables, lists, and figures.                                | PDFs and structured reports                         |
| Document-level              | Keeps an entire short document as one chunk.                                                       | Short FAQs and policies                             |
| Metadata-aware              | Uses attributes such as source, product, version, or section to organize chunks.                   | Large or multi-tenant knowledge bases               |
| Late chunking               | Creates contextualized chunk embeddings from representations of a larger text.                     | Documents where surrounding context affects meaning |
| Query-time expansion        | Retrieves a small chunk and adds neighboring chunks or its parent section.                         | Questions requiring additional context              |

## 3. Key concepts

- Chunk size: Larger chunks provide more context but may reduce retrieval precision. Smaller chunks offer more precise retrieval but can lose context.
- Overlap: Helps retain information across boundaries, but increases storage and may produce duplicate results.
- Metadata: Stores information such as source, page number, section heading, and chunk ID for filtering and citations.
- Recursive splitting: Tries larger structural boundaries first and uses smaller boundaries only when necessary.
- Parent-child retrieval: Separates the size used for retrieval from the amount of context supplied to the LLM.

## 4. Chunking tools and services

| Tool                           | Main use                                                         |
| ------------------------------ | ---------------------------------------------------------------- |
| Docling                        | Open-source document parsing, structure extraction, and chunking |
| Unstructured                   | Document ingestion, partitioning, and chunking                   |
| Amazon Bedrock Knowledge Bases | Managed RAG ingestion, chunking, embeddings, and retrieval       |
| Google Cloud Document AI       | Managed document and layout parsing                              |

## 5. Recommended approach for Spring AI RAG

For a Spring Boot documentation assistant using Spring AI, Ollama, and PGVector:

1. Start with structure-aware recursive chunking.
2. Preserve source filenames, original PDF page numbers, and section headings.
3. Introduce overlap only if evaluation shows that boundary loss hurts retrieval.
4. Consider parent-child retrieval when a relevant passage lacks enough context.
5. Evaluate retrieval using Recall\@5, MRR, context precision, and citation accuracy.
6. Consider Docling or Unstructured to avoid implementing document parsing and chunking yourself.

Remember: There is no universally best chunking strategy. The right choice depends on document structure, query types, embedding models, and measured retrieval quality.
