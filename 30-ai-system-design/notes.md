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

