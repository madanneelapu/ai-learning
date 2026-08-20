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
*  Mathematical representation of text. But why is this needed?
*  LLM's don't do a simple text search.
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
* Similar tokens live together in a N-dimensional space.
* They form clusters of words.
* The next word is picked form a cluster.
* **Embedding math:** v("king") - v("man") + v("woman") ≈ v("queen")
* **Vector DB =** search by meaning using those numbers(embeddings)


# Transformers Architecture:

Input text  
Tokenize  
Convert to embeddings  
Add position info  
Pass through layers:  
	- attention: Each word looks at all other words  
	- feedforward:   
Output next word / answer  

