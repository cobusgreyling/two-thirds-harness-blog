# Two-Thirds of Multi-Agent Intelligence Is Harness

![Two-Thirds of Multi-Agent Intelligence Is Harness](images/header.png)

When a multi-agent system solves a complex task, who deserves the credit?

The LLM that generated the reasoning, or the three-layer optimisation architecture that made the reasoning usable?

---

## In short

A new IEEE survey paper systematically maps the evolution from classical multi-agent systems to LLM-based multi-agent systems.

The detail is extensive...16 pages, 142 references, covering everything from swarm intelligence to device-edge-cloud deployment...

What caught my attention is Fig. 5.

The paper proposes a hierarchical optimisation framework for LLM-based multi-agent systems spanning three layers:

- Model layer,
- Knowledge layer
- System layer

The authors frame this as the mechanism through which multi-agent systems achieve adaptive evolution.

**Two of those three layers are harness engineering.**

The paper just doesn't call it that.

I've been writing about the harness as the operational logic that wraps around the model...

The runtime orchestration that turns a stateless function into a persistent, tool-using, self-correcting agent.

This paper arrives at the same structural insight from the opposite direction...control systems researchers studying multi-agent coordination, not AI developer-tools engineers studying coding agents.

The convergence is worth paying attention to.

---

## Three layers

The paper defines the hierarchical optimisation framework as follows...

![Three-Layer Hierarchical Optimisation Framework](images/three_layer_framework.png)

*https://arxiv.org/pdf/2604.18133*

![Optimisation Table](images/optimisation_table.png)

**The model layer** is what everyone talks about.

Fine-tune the LLM. Optimise the prompts. Apply RLHF. This is model engineering, improving the reasoning engine itself.

**The knowledge layer** is where it gets interesting.

The paper describes mechanisms where agents generate language-based self-reflection signals and store them in memory to inform future attempts. It collects experience from training tasks through trial and error and uses successful trajectories as in-context examples during inference. World models that allow agents to internally simulate action outcomes before committing to them.

**This is not model engineering. This is memory management.**

Context engineering. Experience accumulation. Retrieval.

Every mechanism the paper describes in this layer,

- storing reflections,
- curating trajectories,
- simulating outcomes

is a harness-level operation.

The model doesn't decide what to remember. The harness does.

The model doesn't manage its own context window. The harness does.

The model doesn't build its own world model. The harness integrates one.

I wrote about this pattern in *Context Engineering Is the Real Product* the 5-stage adaptive compaction pipeline, tool result optimisation, event-driven system reminders. These are all knowledge-layer operations in the paper's framing. They just live in the harness, not the model.

**The system layer** is even more explicitly harness territory. This is orchestration. Routing. Resource management. Load balancing across heterogeneous models. None of this is model intelligence. It's infrastructure intelligence — and it lives entirely in the harness.

---

## 2:1

Count the layers...

![Layers Mapping](images/layers_mapping.png)

- Two out of three optimisation layers are harness.

The paper's own framework, designed by control systems researchers with no particular stake in the harness-vs-model debate, independently confirms the structural reality...

**The majority of what makes multi-agent systems work is not the model. It's everything around the model.**

In a recent post, I traced five model-level failure modes...instruction fade-out, context overflow, doom loops, premature completion, error recovery...

And showed that in every case, the failure originates in the model but the fix lives in the harness. The paper extends this pattern from single agents to multi-agent systems, and the ratio gets worse, not better.

---

## Builders

If you're building multi-agent systems, the paper's three-layer framework gives you a useful mental model...

**Don't over-invest in the model layer**

Fine-tuning and prompt optimisation matter, but they're one layer out of three. The knowledge and system layers, your memory architecture, your context management, your deployment topology, your routing logic...are two-thirds of the optimisation surface.

**Treat communication as a first-class engineering problem**

The paper documents three emerging protocols (MCP, A2A, ANP) and highlights pruning strategies for reducing communication cost. In multi-agent systems, the inter-agent communication layer is often the bottleneck.

Not the reasoning capability of any individual agent.

**Design for heterogeneity**

The system layer's device-edge-cloud architecture assumes that different models run at different scales with different latencies. Your harness needs to route intelligently between them. The confidence-aware escalation pattern, where low-confidence edge inference triggers cloud-based assistance, is a harness design pattern, not a model training technique.

**Plan for co-evolution**

If your multi-agent system will eventually need to coordinate LLM-based planners with classical controllers, the interface design is the hardest part. Start there.

---

## The pattern continues

![Transitions](images/transitions.png)

One thing to optimise and two things to engineer.

The model layer is science.

The knowledge and system layers are engineering.

And in production, engineering wins.

**The model gives you intelligence. The harness gives you a system.**

**Two-thirds of multi-agent intelligence is harness.**

---

![Agent Architecture](images/agent_architecture.png)

*[Multi-Agent Systems: From Classical Paradigms to Large Foundation Model-Enabled Futures](https://arxiv.org/pdf/2604.18133)*

> With the rapid advancement of artificial intelligence, multi-agent systems (MASs) are evolving from classical paradigms...

---

*Cobus Greyling*
