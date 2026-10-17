# Which model to choose?
- Feature A: AI code generation.
  - Quality is important
  - Latency is ok.
  - Better reasoning model is needed.
- Feature B: AI Autocomplete
  - Speed is important. Under 100ms response.
  - Using reasoning model may be slow and also too costly.


# 4 Axis framework:
- Capability: Can it do the job? & How well it can do? (Quality)
- Cost: Can we afford it? Per request and at scale.
- Latency: How quickly does the matter respond? But, its not about 2ms vs 100ms. Its about, does it match what we are trying to accomplish? Is it fast enough for the usecase?
- Privacy: Is it safe to use? Where does our data go? Does it comply with legal or regulatory requirements?

> Model capability is a profile. Not a socre. Its the trikiest thing.

# Capability: Model Cluster into Tiers
- Premium -- newly introduced. Highest capability.
- Frontier -- Maximum capability
- Mid-tier -- strong and practical. The work horses of production AI.
- Small -- fast and cheap
- Specialized -- purpose-built

Which tier you need for a particular use-case?

# Cost
Token cost (Cost per  unit of intelligence) is going down.
but, cost of model invocation is increasing.
Why? 
- More reasoning per request. Consumes more tokens.
- Larger context windows
- Multiple model calls per task
- Retries and verification
  
Intelligence is becoming cheaper to purchase, but applications are consuming more intelligence per task. The real economic question is whether the additional intelligence creates enough value to justify its total cost.

# Open Weights
- Meta released a model as Open weight.
- Open weight -> Mass exploration -> Research Accelerates -> Competition intesifies -> Providers respond (lower their prices).
- Advantage: Fine tuning is the multiplier. You start from a foundation; not zero.

# Geopolitics
- EU data cannot leave Europe. So we may not be able to use OpenAI.
- US export controls
- Model availability is not universal. Where your users are? what industry you are in? Where your data resides?

# Latency
- TTFT - Time to first token. Eg: Chatbots, code assistants need it to be lower.
- Total Generation time. Eg: Batch jobs, pipelines
- Reasoning models may need 10-60secs TTFT. So do not consider reasoning models for lower TTFT.
- Latency and Privacy are hard requirements. 

# Privacy
- Spectrum of models:
  - Fully Cloud API
  - Enterprise Zero-Data-Retention: eg: Anthropic zero data retention.
  - Self-Hosted
  - On-Device: Edge models/ Edge inference.
- More privacy; less capability
- Always start with privacy first.

# Benchmarks
- They are just a rough filter. Not something we can rely on.

# Model Evaluation
- Step-1: Ask what are the requirements for these 4-axis
- Step-2: Start with privacy and/or latency. 
- Step-3: Select tier (capability). Low latency requirement shall rule out frontier models.
- Step-4: Compare cost and latency
- Step-5: Test with actual data. Run evals.

# Use cases

> 4 Axes, 4 Tiers, 5 Steps

### Code Review Assistant
- For a fintech startup
- Requirements: High capability, low volume, relaxed latency
- Privacy filter: Enterprise data protection should be ok.
- Tier: Frontier or strong mid tier. needs strong reasoning.
- Cost: if its a small company; then low volume; then choose frontier model
- Test 2 or 3 models with data.

### Autocomplete in a Mobile app 
- Latency is hard requirement. TTFT matters.
- Privacy: Assumed that we don't care about privacy here. 
- Tier: Small model.
- Cost: Volume is going to be high. So pick a small model.

### Patient Support Chatbot
- Privacy is a hard requirement.
- Latency is next.
- Tier: Capability moderate. Common Q&A, triage.
- Cost is significant.
- Self hosted model or HIPPA complaint model (market does not have one yet)

### Chatbot for Internal employees
- Latency comes first
- Zero data retention Cloud APIs are a good choice.

# Trade offs
- Reasoning -- Capability over latency and cost
- Small -- Cost and latency over capability
- Open-weight -- Privacy over easy deployment and sometimes capability 

# Provider's Philosophy
- OpenAI: Ecosystem. Build more reasons for users to stay.
- Anthropic: Constitutional AI. Saftey first. Very good at tasks; where stakes are high.
- Google: TPU's, Worlds largest dataset, Billions of users.

# What is the model actually doing?
-  LLM's cannot truly reason. They output next token based on previous tokens.
-  LLM cannot backtrack. If the token is wrong; then the consequtive tokes also get effected.
-  So LLM's are given ability to generate tokens just for themselves so that they can backtrack and correct. These tokens are not for users; its like LLM's scratch pad.
-  A hidden chain of thinking: Plan; verify, reconsider, iterate -- then answer.
- Input tokens -> Thinking tokens -> Output tokens
- The training for thinking tokens is very different from training for output tokens.
- Open AI does not show the thinking tokens; Anthorpic does.
- You pay for the tokens you cannot inspect. Transperancy issue.

  > An idea in works: Take a smaller model; for easy problems make it think less and answer fast. But for complex problems make it think longer and then answer. Instead of spending time on training to make it more capable; make it think more to make it more capable. Inference-Time compute scales capability.


# How are models trained to reason?
- Two different objectives/targets:
  - Standard training: most likely next token?
  - Reasoning training: Token that reaches a correct answer?
- Reinforce the correct chain of thinking.
- Reinforced Learning: Rewards the right answer and penalize the wrong answer.
- Models figured out the strategies on its own:
  - Self verification
  - Breaking into sub-problems
  - Trying alternatives when stalled
  - Catching its own errors
- For example: DeepSeek was not thaught how to reason; only incentivised the right answers.


# Configure the thinking 
- At runtime in production; control how much thinking you want the model to do.
- Its per query.
- Examples:
  - GPT-5.x: none, low, medium, high, xhigh.
  - Anthropic: low, medium, high, xhigh, max.
- 'Medium' effort is the usual choice.
- Reasoning tax: Model may perform worse; if we configure it to think a lot even for as simple task. Overthinking reduces quality.
- When not to reason:
  - Simple factual lookups
  - High-throughput, low-latency apps
  - Patterns already in training data

- Reasoning is not a substitute for decomposing complex problems. We have to do that. Not LLM. If there are A,B,C problems; we have to decide which model to invoke for which problem. Don't offload it to LLM and ask it to think for 5mins.
- Build a good pipeline to make this decisions and then apply reasoning surgically; where it is needed.

- Spend compute where it adds value.

# Benchmarks
### What benchmarks do?

  | WHAT IT ASKS | HEADLINE BENCHMARKS |
  |---|---|
  | Does it know things? | MMLU, MMLU-Pro |
  | Can it write code? | HumanEval, SWE-bench Verified, Terminal-Bench |
  | Can it reason like an expert? | GPQA Diamond |
  | Can it solve difficult math problems? | MATH, AIME |
  | Do people prefer its answers? | LMSYS Chatbot Arena |
  | Can it retrieve information from long contexts? | Needle-in-a-Haystack, RULER |
  | Can it plan and use tools effectively? | BFCL, τ-bench |
  | Can it follow precise instructions? | IFEval |
  | Does it tell the truth? | SimpleQA, TruthfulQA |
  | Can it complete real professional work? | GDPval |
  | Can it work reliably in my application? | Task-specific end-to-end evaluations |
  | Can it understand images and visual information? | MMMU, MathVista |
  | Can it understand multiple languages? | MGSM, FLORES-200 |
  | Can it resist harmful requests and attacks? | HarmBench, JailbreakBench |
  | Can it retrieve relevant documents? | MTEB, BEIR |
  | Can it generate grounded answers from documents? | RAGAS, ARES |
  | Can it process long documents accurately? | LongBench, RULER |
  | How fast does it respond? | Time to First Token (TTFT), tokens/second |
  | How efficiently does it use resources? | Cost per task, VRAM/RAM usage, throughput |
  | Does it produce valid structured output? | JSON/schema validity, structured-output task accuracy |


### Be a critic
- Only score. No date, no methodology
- 2 or 3 points difference is just noise.
- Quitely exclude some benchmarks.
- Older than 6 months
- Comparision must be within same teir
- Shots? Temperature? Who ran it?
- Benchmarks are used only for filtering; not selecting the model.
- Shortlist based on bench marks; but evaluate with your data and your use-case.

### Why benchmarks lie?
- Contamination: Models already know the questions.
- Goodhart's Law: When a measure becomes a target; it ceases to be a good measure. 
  - Eg: models are optimized for a particular benchmark; rather than actual usecase. 
  - Analogy: Teaching a student to ace the exam; rather than solve real problems.
- Saturation: Most models are at the same level.
- Cherry-Picking: Tested against 15; but published only 6.
- Missing dimensions: Benchmarks measure only selected capabilities and may overlook reliability, cost, latency, safety, and performance in real-world workflows.

  > Hallucination-Accuracy Paradox: Model speaks 34% more confidently when its wrong.

  > Benchmarks scores are like lab tests. Not realtime test.

### What can we do?
- Benchmarks mostly do not measure what a production system actually needs.
- Someone else decides whats good and reports out.
- Self evalutation: your criteria, your data, your interpretation.
- Take real inputs from your domain.

# Eval
- Eval has 2 things
  1. Representative inputs from your real workload.
  2. A way to score the outputs.
- Evals have to be well chosen. 20 or 200 or a few hundred.
- Take failure cases too.
- 3 families of Scorers:
  - Programmatic check: JSON parse, code compile and tests pass, domain numbers match etc.
  - Human Ratings: Humans review the LLM output. But this does not scale.
  - LLM as judge: Ask another model to rate the actual model's responses. Use a Rubric - The criteria used to judge the quality of a response.
- **Bias**
  - Verbosity bias: LLM thinks verbose response is more quality. Mitigate: add rules to Rubric.
  - Position bias: LLM thinks the first models answer is good. Mitigate: Flip the order.
  - Self-preference Bias: Bias towards Judge's own family model's style of outputs.Mitigate: Judge from a different family
- **The Golden Set:**
  - Private, trusted, ground truth collection of examples.
  - Keeps evolving.
  - Real inputs from your workload.
  - Pull from logs
  - Pick the failure paths
  - Write the Rubric First; before even the first run happens.
  
### Eval tools

| TOOL | WHAT IT GIVES YOU |
| :--- | :--- |
| Inspect (UK AISI) | Datasets, scorers, viewer -- free |
| OpenAI Evals | Registry-based, reproducible |
| Braintrust | 80M round at 800M, early 2026 |
| LangSmith, Phoenix | Logging, scoring, regression UI |
| Promptfoo | Red-teaming -- acquired by OpenAI |

### Eval Gate
- what if a cheaper model released? 
- what if a more capable model released?
- What if provider silently updates model?
- Models drift; so always run through the Eval Gate. Deploy only if it passes.
- Eval gate is like a regression test. We have to set thresholds for pass/fail.
- Don't look at just aggregate results; also see the per-category brakedown.
- Cost, latency
- Eval is a permanant gate.

  > Use Model's full dated snapshot number. Not just the alias. For example, Claude Opus 4.8 is an alias. Its not SemVer.

### Safe Model Upgrade
- Gate every model chnage on a regression eval.
- Pin to dated snapshots.
- Passing offline earns a canary rollout.

# Model Router
- A Large reasoning model with set to lowest reasoning effort is still 25x costly; latency problems etc.
- Every user request must be triaged; before it reaches any model.
- A separate Lightweight classifier model can be used for triaging.
- If classifier is in doubt; then route up; send it to the frontier model.
- RouteLLM, Martian

### Routing strategies
- You need high volume of requests. For low volume router may not add much value.
- Imperfect router --> wrong classification.
- Based on Query complexity, Task type/category, User tier/subscription/plan.
- Confidence-Based cascading: Small model returns answer with a confidence score. If the score is low; then re-send request to frontier model.
- A Mediocre router still valuable.

Ask these questions in interview:

| WHAT YOU ALREADY HAVE? | START WITH |
| :--- | :--- |
| Well-defined query categories | Task type classification |
| No clear categories | Confidence-based cascading |
| User tiers in the business model | User tier routing |

### Failure mode
- What if smaller model gave confident wrong answer?
- Layer-1: Be conservative with forntier model. when in doubt; route up.
- Layer-2: Check the output from small model.
- Layer-3: Quality monitoring: Take a sample of requests that went to small model. Send them to frontier model and compare the responses. If the responses differ largely then may be we need to tweak the router. 


### When not to use router
- Low volume of requests
- Router routes 95% of your queries to frontier anyway. Eg: Legal analysis, scientific reasoning, multi-step code.
- Early-Stage products: not enough query distribution yet.
- When operational maturity for multi-model system is an overhead.

