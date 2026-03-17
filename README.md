# Embodied AI Research Notes

*Bingxi — UNC DS '29*

---

I have no prior background in robotics research. This past week I started with Prof. Ding's papers as my entry point into embodied AI, using Claude to work through them alongside the primary sources. These are the questions that came up.

---

The first thing that struck me about Prof. Ding's work was that it has an internal logic. EmbodiedGPT asks how a language model can talk to a robot's motors — it builds a bridge through feature vectors and chain-of-thought planning. But once you understand that paper, the next question writes itself: what happens when the robot needs to handle objects it has never seen, with physical properties the language model can't infer from shape alone? That's PhyGrasp. And once you have a system that can reason about physical properties, the next bottleneck becomes obvious — a two-finger gripper is a toy compared to what a human hand can do. That's DexHandDiff. Reading them in order felt less like reading separate papers and more like watching one person think through a problem across several years.

---

The question I got most stuck on was tactile sensing. The papers mostly sidestep real touch — they predict contact maps from vision, which is clever, but it means the robot is doing open-loop contact. It plans where to touch but can't feel whether it worked. I kept asking: why can't robots just do what human skin does? The sensor density gap is real, but the more I looked into it, the more I thought the harder problem was the processing architecture. Human skin doesn't flood the brain with raw data. The spinal cord handles contact reflexes locally, in around 20 milliseconds, without waiting for higher cognition. Current robotic systems send everything to a central processor and back — the round-trip latency is 5 to 10 times worse. When I looked this up I found it maps onto active research areas: event-driven sensing, which only transmits signal on change rather than continuously, and local reflex controllers that mirror the spinal cord architecture. The pieces exist. The integration doesn't yet.

The other question I kept returning to was the Sim2Real gap for contact-rich tasks. The standard approach is to simulate contact physics accurately — soft-body mechanics, friction, deformation. My instinct was that this framing might be wrong. If you physically interact with a real object a few hundred times and record what the sensors see, you don't need to model the physics — you have the data. The simulator becomes a retrieval system rather than a physics engine. You query real interaction data instead of computing contact equations. When I looked into this I found it connects to work on neural simulators and learned contact models, which are exactly trying to do this. The gap between where that research is now and where it needs to be to work for arbitrary objects is still large, but the direction feels right.

---

I'm aware that coming up with an intuition and then discovering it has a name is not the same as doing research. But it made me want to understand what the actual open problems are — not the ones that have been solved and written up, but the ones the field is currently stuck on. That's what I want to find out.

---

*All of the ideas here are my own. My English isn't strong enough to write this fluently, so I used AI assistance for the prose. The thinking is mine.*

*March 2026*
