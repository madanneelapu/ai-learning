# Language Models

* A language model predicts the next token(word) based on all the previous tokens(words).

* 2 Types of Language modeling tasks:

    * **Autoencoding tasks:** Convert words to numbers and then back to words	

    * **Autoregressive tasks:** Predict future values based on past values; predict next words in a sequence. Eg: ChatGPT 


# LLM Training

3 stages to train an LLM:
1. **Pretraining:** Train it with lot of text.
2. **Instruct tuning:** Train it with instruct data set: prompt-response pairs.<br>
	**RLHF:** Reinforcement Learning from Human Feedback.
3. **Fine tuning:** Train for a more specific dataset.


# Tokens
* Mathematical representation of text. But why is this needed?
* LLM's don't do a simple text search.
* They understand the semantic(meaning) of text.
* The smallest unit of "meaning" is called "token".

# Tokenization
* Use online tools like Token visualizer to get some idea.
* Strategy changes based on Tokenizer.
* Text is broken down based on frequency of occurances of words/sub-words.
* Uses greedy longest-match = always pick the longest valid token while splitting text.
* more common words get their own token.

# Embeddings aka Vectors:
* Model learns by picking up "features" from the training data.
* It adjusts/tweaks these "features" as it learns with more and more data.
* **Feature matrix:** A matrix of numbers. Columns are features; Rows are tokens.
* **Vector** is a list of numbers used to describe something.
* Imagine describing a toy:
    ```
    Color = 3
    Size = 7
    Softness = 5
    Toy = [3, 7, 5]
    ```
* **Embedding** is special type of **vector** that describe meaning of text.
* Simple example:
    ```
    "doctor" → [0.2, -0.4, 0.9, ...]
    "physician" → [0.21, -0.39, 0.88, ...]
    ```
* These are very similar numbers; because meanings are similar.
* Model tokenizes text;
then processes all tokens together (with context + attention);
then produces embeddings that capture meaning.
* Model tweaks these embeddings as it learns (Back Propagation).
* Embeddings are temporary during model execution unless you explicitly store them.

## How are these embeddings compared?
* **Cosine similarity:** Cosine gives a value between -1 and 1.

    | Value | Meaning                     |
    | ----- | --------------------------- |
    | 1     | Same meaning (very similar) |
    | 0     | Unrelated                   |
    |-1     | Opposite meaning            |

* "doctor" vs "physician" ≈ 0.95 (very close)
* "doctor" vs "car" ≈ 0.1 (not related)

* **Euclidian distance:** TBD
	* Measures physical distance between points.
* **Dot product:** TBD
	* Measures how strongly two vectors align. 
* Similar tokens live together in a N-dimensional space.
* They form clusters of words.
* The next word is picked form a cluster.
* **Embedding math:** v("king") - v("man") + v("woman") ≈ v("queen")
* **Vector DB =** search by meaning using those numbers(embeddings)

# Parameters-to-Token Ratio
* The ratio describes how much training data a model sees relative to its number of parameters.
* Parameter-to-Token ratio must be well balanced.
* Modern AI favors training models on much more data per parameter, but the exact ratio is not fixed.
* From Chinchilla scaling laws the optimal training roughly: 20 Tokens per Parameter
* Industry is pushing this further.

# Attention
* Model considers all the text and identifies the important parts (attention).
* Attention doesn't necessarily mean "importance" in a general sense. It means how much one token uses information from another token for the current computation.
* Paper published by Google: https://research.google/blog/transformer-a-novel-neural-network-architecture-for-language-understanding/

![attention-google-example.png](../static/attention-google-example.png)


### Attention, QKV & KV Cache

Example:

> **“The cat sat on the mat because it was tired.”**

When processing **“it”**:

- **Q (Query)** → `"it"` asks: *What does this refer to?*
- **K (Key)** → `"cat"` says: *I’m an animal/subject.* `"mat"` says: *I’m an object.*
- **Q × K** → `"cat"` gets a higher relevance score than `"mat"`.
- **V (Value)** → information from `"cat"` is used to understand `"it"`.

```text
Q(it)
  ├── K(cat) → HIGH → use V(cat)
  └── K(mat) → LOW
```

**KV Cache:** During generation, the model stores the **K and V of previous tokens** and reuses them instead of recalculating them for every new token.

**Q + K → where to look**  
**V → what information to use**  
**KV Cache → reuse previous K & V**

# Transformers Architecture:

* Solve "whats the next token?" problem.
* Predict the next token.
* Uses embeddings and word positions, and entire text 
* Can do it parallel; as opposed to 1 word at a time.
* Each token "asks" every other token "how relevant are you to me?"
* Builds a context aware representation.
* Transformer dynamically refines(transforms) embeddings into context-aware representations.
* Transformers are used in both training and inference.


### Transformer Layers
```
Transformer Layers (repeated N times; 12 layers, 24 layers, 100+ layers)
├── Multi-Head Self-Attention
├── Add & Norm
├── Feed Forward Network (FFN)
├── Add & Norm
```

* **Attention**: What other tokens should I use information from?
* **FFN**: Given the information I've gathered, what transformation should I perform?
* The Transformer repeatedly does both.

### Training pipeline
    
```
Text → Tokenizer → Tokens
    → Embedding Layer → Embeddings + Positional Encoding (vectors)
    → Transformer → Context-aware representations [[Attention → FFN] × N layers]
    → Output layer → Predictions (Predict probability distribution)
    → Compare with actual (Compute loss)
    → Backprop (Which weights caused this mistake?)
    → Update weights(parameters)

This repeats billions of times
```

### Inference pipeline

```
Text → Tokenizer → Tokens
	 → Embedding Layer → Embeddings + Positional Encoding (vectors)
     → Transformer 
	 → Predictions [probabilities (top-k / top-p / temperature)]
     → Output tokens
     → Append token to context

repeat.
```

### More notes
* Transformers Input processing(read) in parallel but; Token generation(write) sequentially.
* During inference, Transformer uses KV Cache to store previously computed attention data to avoid recomputation.
* After training, only the learned weights remain — everything else is temporary computation.
* After training, the model mainly consists of: Weights (parameters).<br>
    ```
    Learned parameters
    │
    ├── Token embedding parameters
    ├── Attention parameters
    ├── FFN parameters
    ├── Normalization parameters
    └── Output/LM-head parameters
    ```
* Model ≠ database.
* If you want memory: Use vector DB (RAG).
* Model alone: Cannot recall exact training data reliably.

> LLMs hallucinate because they generate the most probable answer, not the most accurate one.

# Context management
### Context length:
* Max number of tokens an LLM can process in a single interaction.
* Input tokens + output tokens.
* Measured in no.of tokens.
* So:<br>
    If context window = 128K<br>
    Your input = 120K<br>
    Max output possible ≈ 8K (not full 128K again)<br>
* You fill it with:
  * prompt
  * chat history
  * system instructions
  * model response
* LLM's are stateless. No Memory.
* Full conversations are passed to backend.
* Illusion of state; but no state.


# RAG
* How can make a model familiar with our business specific context ?
  May be fine-tune the model with our data and information.
* But what if data/info changes in future. Fine-tune again? sometimes its too much data.

