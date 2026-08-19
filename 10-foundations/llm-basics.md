# AI
* Simulates Human intelligence
* Learns patterns from data
* May detect patterns humans might never notice
* Needs a lot of data to be trained; but, quality of data also matters a lot.
* AI cannot understand logic. It only derives patterns
* **Data bais** is one of the biggest AI challenges. Quality data is necessary; otherwise AI would infer wrong patterns.
* **Unintented corelations:** Not corelating the actual subject; instead corelating other areas. For example: Recognising the animal by corelating the environment around it instead of the characteristics of the animal itself.
* This concept of learning from data is called **machine learning**
* **Supervised** machine learning; just like how we teach a kid what a banana looks like.
* **AI** is a broader concept. The end goal. *What the system can do?*
  * eg: Understanding a language; recognising images, making decisions etc.
* **ML** is an apporach to achieve AI. Learning from experience(data). Improve without explicit programming. A methodology; not the end goal. *How it learns to do it?* 
* Not all AI uses ML. AI may combine multiple ML models.
  


# LLMs
* Modeling statistical patterns of human language
* Predicts the next word based on the patterns it had seen before in human language
* Maintain context across longer pieces of text
* Models build a rich mathematical representation of the meaning, context and all the words.

## Transformers:
* **Attention** to weigh the importance of "a word" in relation to every other word in your input.
* Eg: The word bank appears in various contexts (a) Financial bank (b) River/Nature
* Model pays attention to these contexts when learning
* Each new word is predicted based on everything thats inputted or generated before it.
* A transformer is that:
  * reads all words in a sentence at once.
  * understands how they relate to eachother
  * and decides what each word means based on context
* Eg: "I went to bank to deposit money"
* A model uses attention to focus on: deposit, money.
* So it understands: bank is financial.
* Attention = focus on important words.
* The question we ask an LLM is called a Prompt
* The prompt sets a context for the LLM

## Whats a model?
* LLM is a massive collection of numbers.
* LLM is not a standalone executable.
* Its just numbers and weights
* Hence we need **Inference Engines** to load, organize the parameters, perform mathematical operations; effectively use GPU to perfrom computations etc. Eg: Tensorflow.
  
## LLMs
* **Large** represents number of parameters
* **Parameters** are individual pieces of knowledge that model acquires.
* Hundreds of billions of parameters

> Transformer: How model is built (design/blueprint).<br>
> LLM: A big model built using transformer.

## Model size
* GPT-3: 175B parameters
* Each parameter takes roughly 4 bytes of memory.
* GPT-3 roughly takes 700GB memory for parameters.
* GPT-4 roughly has 1Trillion parameters
* however, bigger is not always better.
* Meta Llama has 7B parameters
* A well trained smaller model can out perform larger model at a specific task.

## Training
* Initially all parameters are random
* Model makes a prediction; verifies with training data; understands its mistake; performs *Back propagation* to identify which parameters led to this mistake and adjusts them.
* This happens parallely, continously, context aware.

## Inference
* Using a trained AI model to give input and get output.

## Text processing
* Computers process numbers; not words
* For an LLM; text meaning must be converted to number.
* This process is called **Tokenization**
* Assign numbers for words (not letters)
* Capture meaning at sub-word level
* Tokens are basic units of LLMs

## Tokenization
* Reduces vocabolary size
* Recognizes word formation patterns
* Handles new words by combining familiar pieces
* Eg: (for illustration only)
  * TOKEN  
  * TOKENIZATION = TOKEN + IZATION  
  * IONIZATION   = ION   + IZATION  
* TOKEN can be reused and IZATION can be reused.
* So effectively both input and output of an LLM are just sequence of tokens
* Common words get their own tokens. Eg: the, is, and... etc
* Less common words are split
* No standard tokenization pattern.
* Each model has a distinct tokenizer
* The same tokenizer must be used for both training and inference.
* Use this link to see how it works https://platform.openai.com/tokenizer


> Tokens = What goes in/out.<br>
> Parameters = What the model knows

## Tools
* **OLLAMA** is an Inference runtime for local LLMs. Pulls, installs, runs models.
* **HUGGING FACE** is Central repo for pre-trained models and data sets.
* **LANG CHAIN** is Framework/toolkit to build apps, workflows, chains, agents.


> **Defensive programming** is crucial when developing with LLMs.<br>
> Because LLMs can give responses in unexpected format, be creative, hallucinate.<br>
> Use **Structured prompts** so that the response is less likely to cause and error.

## Prompts
* The quality of response depends heavily on how well the prompt is structured.
* Consice yet precise
* Intent is to narrow down the possible answers.

### Chain of thought prompting
* Instead of asking for an awnser. Ask to walk through its reasoning step-by-step.
* For complex tasks. Not for direct/simple tasks.

### LLM conversations
* **Single turn** focuses on the current prompt. Straight forward tasks.
* **Multi turn** Each new prompt is understood in the context of everything that happened before it.
* LLMs does not have any memory of the past interactions. Each interaction is a single turn. LLMs are stateless.
* Then how does multi-turn work? 
  * Developers are responsible for maintaining the history.
  * Track conversational history & send the entire conversation along with every consequtive prompt.

## Context Window
* The maximum amount of text an LLM can process in one interaction.
* Acts as model's *working memory*.
* Will be measured in *X-number of tokens*
* GPT-4 has 127K tokens
* This includes input, output, conversation history and everything.
* So we need to prioritize which history to keep. So that we have enough room for output. Use 50-75% of theoritical limit.

## Structured Messages
### System messages
* Treated as persistent instruction
* sets role/persona
* Authoritative - Shapes behaviour
* Not directly addressed in response
* Remains actively enforced in multi-turn conversations.
* System messages are not lost even when the context window is truncated.
* only 1 system message per conversation. 
* Can change in the middle of conversation. But be cautious; it can bring in some inconsistencies.

### User messages
* Queries/Input

### Assistent messages
* AI responses

#### Examples of strutured messages

**System message:** You are a patient programming instructor who teaches complete beginners. Use simple language, provide basic examples, and explain concepts step by step.<br>
**User message:** How do I handle exceptions in Java?

**System message:** You are a senior Java developer focused on enterprise best practices and production-grade code. Emphasize error handling patterns, logging, and maintainability.<br>
**User message:** How do I handle exceptions in Java?

**System message:** You are a cybersecurity expert specializing in secure coding practices. Focus on security implications and preventing vulnerabilities.<br>
**User message:** How do I handle exceptions in Java?


## LLM Configuration parameters:
Not available in UI. Only API accessible.

### Temperature: 
* Controls the Randomness.
* Spreads the probability.
* Predictability vs Creativity.
* 0 = Always pick the highest probability response. Factual interactions.
* 0.7 - 0.8 is the sweet spot. Developer preferred for general purpose app. 
* Adds creativity & interactive feel.
* Higher temperature enables more diverity in word choices.
* Low: Consistent, predictable outputs
* High: Creative alternatives
* Middle: Production systems, some variation

### Max Tokens:
* user defined soft limit within the context window. 
* Sets absolute length limit.
* Counts prompt + response tokens.

### Top K and Top P Sampling:
Works along with temperature (for selecting the next word).

### Top K:
* K = 50 : Consider only top 50 tokens
* Zero probability for all others.
* **Limitation:**
  * Model might be very certain about a word (90%) but still considers less probable options
  * Fixed K ignores probability distribution.

#### Top-K = fixed count filtering
**Example: K = 3**

| Word   |    Probability |
| ------ | ------------- |
| apple  |           0.40 |
| banana |           0.30 |
| mango  |           0.20 |
| car    | 0.05 ❌ removed |
| sky    | 0.05 ❌ removed |


### Top P (Nucleus sampling):
* Takes highest probability words until cumulative probability reaches P (e.g., 90%)
* More adaptive than Top-K.
* Top K and P can be combined.
* Parameters control variance intelligently.
* Temperature scales entire distribution.
* Top-K/P eliminate truly unlikely options.

#### Top-P = probability-based filtering (smarter)
Instead of fixed count, use cumulative probability
**Example: P = 0.8**
| Word | Prob | Cumulative |
|---|---:|---|
| apple | 0.40 | 0.40 |
| banana | 0.30 | 0.70 |
| mango | 0.20 | 0.90 ✅ stop |

**Only first 3 words considered**


## Structured Outputs:
* Making LLM responses Programatically usable.
* Example Prompt:
```
Analyze the following customer feedback and return a JSON object
- overall_sentiment: (positive, negative, or mixed)
- primary_topics: array of main topics discussed
- pain_points: array of specific issues mentioned
- positive_aspects: array of things the customer liked
- suggesed_improvements: array of actionable improvements
- priority_level: (high, medium, or low) based on the urgency of
Customer feedback: [feedback text here]
```

## Tool Calling :
1. Tell the LLM what tools it can use.
2. The LLM determines and if needed, responds with a choice of tool.
3. Your app runs the function.
4. The results are sent back to the LLM.

## Evolution of Al Integration
* 1st Gen: Simple text completion
* 2nd Gen: Structured outputs
* 3rd Gen: Tool calling

