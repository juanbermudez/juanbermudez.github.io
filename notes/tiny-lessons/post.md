# Tiny Lessons

Hardcoding knowledge gets smoked by machine learning every time. So scale learning down, too.

Let's start with the obvious: I don't think learning has to stop at the boundary of one giant model.

Most people read [The Bitter Lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf) as if scaling only points in one direction: bigger model, bigger cluster, one monolith swallowing every job. Maybe. But as model architectures and hardware keep improving, models are improving along a second axis too: higher intelligence per unit of compute, showing up as a faster **rate of learning** and quicker adaptation rather than raw parameter count.

That's the hypothesis I want to test. What happens when you scale **down** instead of only up? Pair the smallest capable model with the right architecture, clean data, and an optimal training recipe, and you get fast, cheap computation. Once individual calls are that cheap and sharp, you can decompose hard problems, compose specialists dynamically at runtime, and maybe even get real **few-shot learning** on the fly. That few-shot piece is still an open bet, and it's one of the main things I want to test in my experiments.

<ZefCallout label="Working draft" tone="violet">

Working hypothesis. The benchmark comparisons below haven't been run yet. This post lays out the bet I'm building and testing next in Myelin.

</ZefCallout>

## Context rot, drift, and snapping at your agent

Recently I caught myself snapping at ChatGPT in pure frustration. I'd been bouncing across a few tasks in one long exchange, correcting small things as we went, and by the twentieth turn the whole thing was drifting off the rails. It did a terrible job adjusting its behavior, kept slipping back into habits I had already corrected, and lost track of what was still open versus what was done.

That's what always-on agents feel like today. On short, single-task prompts they look brilliant. Put them in a long sequence juggling multiple tasks and the context starts rotting. The model has no deterministic way to track what actually changed, which instruction superseded an older one, or which task is active right now. Everything gets dumped into one growing transcript and left to soft attention.

Now imagine pushing that same monolithic setup into an always-on, full-duplex agent: streaming live audio, screen changes, tool outputs, background work, and memory straight into one giant window. Even if inference gets ten times cheaper, streaming every raw token into a single context is a brutal way to spend compute, and most of that stream is noise that speeds up the rot.

The alternative pairs **deterministic state tracking** with **cortico-thalamic control**. Code keeps an explicit record of active tasks, superseded constraints, and delivery receipts instead of hoping a long transcript remembers them. Small, fast models selectively route which inputs earn attention. Alongside that router, an external cache of tokens (distilled facts, recent corrections, active constraints, relevant spans) feeds just the right slice into the main model at the exact moment needed to shift its trajectory. Loosely speaking, it works like an attention head pulling relevant keys from a cache inside a transformer to steer the next layer, except the gate and the cache sit outside the weights. Because it operates in plain tokens instead of hidden vectors, you can inspect it, fix it when it drifts, and carry it across models.

## Small jobs, plenty left to learn

An assistant spends its day juggling jobs with completely different latency and compute profiles: noticing a change, deciding whether to interrupt, checking whether a coding agent is drifting off the rails, or stopping to reason through a hard bug. There is no good reason all of those should hit the same model with the same bloated prompt.

Working on GHN (my local interaction prototype) and studying [Thinking Machines' interaction-model work](https://thinkingmachines.ai/blog/interaction-models/) pushed me to ask a narrower question: how far down the stack can we push learning? What can a tiny specialist decide locally, what belongs in deterministic state and the external token cache, when should it escalate to a stronger model, and how fast can it adjust when the user corrects it?

## Where does the bitter lesson go?

Richard Sutton is right that hand-coded knowledge loses to search and learning over time. Any pile of manual rules I write today has an expiration date.

So the goal here isn't replacing a frontier model with clever `if` statements. It's pushing learning *into* the smaller components and into how they compose:

- **Model shape.** Alex L. Zhang's [Language Model "Shape"](https://alexzhang13.github.io/blog/2026/shape/) looks at fitting a model's input and output format directly to its role inside a larger system instead of routing every step through free-form chat. For gating and steering, I want small models shaped around calibrated decisions that code can branch on cleanly.
- **Learned decomposition.** Zhang, Zhening Li, and Omar Khattab's [The Mismanaged Geniuses Hypothesis](https://alexzhang13.github.io/blog/2026/mgh/) makes the case for learning how to break tasks apart and compose model calls rather than expecting one giant call to manage itself.

Combine narrow model shapes with optimal small-model training recipes and you get fast building blocks you can assemble at runtime: cheap deterministic state checks first, calibrated small-model waves next, bounded zoom only when uncertain, and a frontier model only when the problem earns it.

## Train the arrangement, not just the parts

Alex Zhang and Omar Khattab's [Language model harnesses are compositional generalizers](https://alexzhang13.github.io/blog/2026/harness/) pushes this a step further. Training a root model directly inside a recursive harness improves length and strategy generalization. The big takeaway is **co-design**: what a small model can pull off depends heavily on the harness around it.

It helps to keep two knobs separate:

1. **Orchestration** controls what the harness tracks deterministically, when a gate fires, which cached tokens get injected, and what code verifies before acting. You can get major gains (or break everything) without touching a single weight.
2. **Training** updates model weights from collected examples and real outcomes.

My bet sits where those two meet. Pair the smallest capable model with the optimal data and training recipe, wrap it in a clean harness, and let runtime decomposition and composition carry the load. The hand-drawn boundaries I build first are scaffolding. They give learning a clean shape to optimize inside, and the numbers should decide which boundaries survive.

## What the priors tell me (and the strongest pushback)

Plenty of work already explores pieces of this space, and some of it pushes straight back against my bet:

| Prior | What it tests | What I take from it |
| --- | --- | --- |
| [RouteLLM](https://arxiv.org/abs/2406.18665) (Ong et al.) | Learned routers picking between strong and weak LLMs from preference data. | Learned routing cuts real cost, though turn-level chat routing is simpler than continuous gating. |
| [MiniLLM](https://arxiv.org/abs/2306.08543) (Gu et al.) | On-policy distillation from larger LLMs into smaller ones. | Compressing capability into smaller weights works, and stays distinct from how you orchestrate calls. |
| [ToolOrchestra](https://arxiv.org/abs/2511.21689) (Su et al.) | An 8B RL-trained controller coordinating tools and larger models. | Closest to the runtime composition bet. Calling a bigger model when needed is part of the design. |
| [Compositional Generalizers](https://alexzhang13.github.io/blog/2026/harness/) (Zhang & Khattab) | Training a model inside a recursive harness to decompose work. | Co-designing model and harness beats evaluating a model in isolation. |
| [Single-Agent vs. Multi-Agent](https://arxiv.org/abs/2604.02460) (matched budget) | Single-agent vs. multi-agent multi-hop reasoning under equal thinking tokens. | **Strongest counterevidence.** Adding calls and specialists isn't free capability. |

That last paper keeps me honest. Decomposition comes with a tax: extra hops, serialization overhead, handoff mistakes, and learned routers that crack out of distribution. Meanwhile, a strong general model with smart caching and a good harness can save a lot of work on its own.

So comparing my cheapest specialist call against a monolith's sloppiest prompt proves nothing. The only honest comparison is **the whole assembled system** under matched budgets and independent outcomes.

## I want to be able to keep it on

There's a practical reason behind all of this. I use AI to expand what I can build and learn. If every recurring check requires the most expensive API available, you can't afford to leave an agent running all day, and most people get priced out of building with it.

Energy matters too, though a smaller API bill doesn't automatically mean lower energy use. Training runs, idle loops, retries, and moving context between components all count. A small model trapped in a wasteful loop can burn plenty.

I also want more of this running locally on the user's machine. When something genuinely needs a hosted model, you should see what leaves the device and decide whether that's acceptable. Same with personalization: you should be able to read what the agent remembered, correct it, export it, and switch providers without starting over. Small models don't give you that by default; the storage format and harness have to enforce it.

## Start with one fair comparison

One useful job is enough to test the bet. Start with a concrete problem: keeping an agent on track across a long multi-task exchange, catching when the user corrects its behavior, and deciding which cached slice of context belongs in the prompt right now.

Give three systems the exact same stream, context, and verifier:

1. A deterministic rule.
2. A small learned specialist (calibrated for the job, and tested on how well it adapts to new cases).
3. A strong general model, given fair context and caching.

Count missed events, false interruptions, wall-clock latency, and total cost, including data collection and training. Log everything the gate threw away so efficiency can't hide blind spots.

<StudioFigure id="mechanics-break-even" />

If scaling down plus runtime composition holds up at a fraction of the total cost, I want to map the exact boundary where it breaks. If the monolith wins cleanly anyway, I want that answer early so it changes what I build next.

[Your Agent Needs a Thalamus](/notes/your-agent-needs-a-thalamus) develops the attention-loop side of this; this post owns the scaling-down and runtime-composition bet.

## Source notes

- Richard Sutton, [The Bitter Lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf) - why general methods that benefit from computation keep winning through search and learning.
- Alex L. Zhang, [Language Model "Shape"](https://alexzhang13.github.io/blog/2026/shape/) - fitting a model's input and output structure to its role in a larger system.
- Alex L. Zhang, Zhening Li, and Omar Khattab, [The Mismanaged Geniuses Hypothesis](https://alexzhang13.github.io/blog/2026/mgh/) - learning how to decompose work and compose model calls.
- Thinking Machines Lab, [Interaction Models: A Scalable Approach to Human-AI Collaboration](https://thinkingmachines.ai/blog/interaction-models/) - continuous interaction paired with asynchronous background reasoning.
- Alex Zhang and Omar Khattab, [Language model harnesses are compositional generalizers](https://alexzhang13.github.io/blog/2026/harness/) - training inside an RLM harness and co-designing model and harness together.
- Isaac Ong et al., [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/abs/2406.18665) - learned routing between stronger and weaker models using preference data.
- Yuxian Gu et al., [MiniLLM: On-Policy Distillation of Large Language Models](https://arxiv.org/abs/2306.08543) - on-policy distillation of larger language models into smaller ones.
- Hongjin Su et al., [ToolOrchestra](https://arxiv.org/abs/2511.21689) - an 8B RL-trained controller coordinating tools and larger models.
- [Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets](https://arxiv.org/abs/2604.02460) - counterevidence showing multi-agent gains do not automatically survive a matched reasoning budget.