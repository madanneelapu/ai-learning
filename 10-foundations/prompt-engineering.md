### Be specific and set the scene.
* Define: Role, Audience, Tone, Format.
* Also tell LLM what not to do.

#### Few Shot:
* Give 2-4 examples of input -> output pairs.
* Usage: format, style, edge cases, classification

#### Chain-of-thought:
* Ask model to reason step by step before giving the final answer.
* Usage: Logic, math, multi-step planning and comparisions

#### Structured Output:
*  Ask explicitly for JSON, Tables, XML or markdown.

#### Constraints and Negative instructions:
* Say what you don't want.

#### Iterative refinement:
* Treat prompting as a conversation; not one-shot.

#### Interview style: let the model ask:
* Give the model a task and ask it to interview you for whatever it needs.


#### Prompt chaining:
* Break complex tasks into steps. Use the output of StepN as input to Step N+1

#### Self evaluation:
* Ask the model to critique or score its own output.
* Remember to fool the model.
* Usage: drafts, code or summaries
