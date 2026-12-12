# Technical Appendix

## 1. Model
  The simulations implement a network epistemology model in the tradition of Bala and Goyal (1998) and Zollman (2007), using the PolyGraphs framework.

**The problem.** Agents choose between two actions. Action A has a known success probability of 0.5. Action B is in fact slightly better: its success probability is 0.5 + ε, with ε = 0.001. Agents do not know this. Each agent *i* holds a credence *bᵢ* ∈ [0, 1] in the hypothesis that B is the better action (success probability 0.5 + ε) rather than the worse one (0.5 − ε).

**Initial beliefs.** Credences are drawn independently from a uniform distribution on [0, 1].

**Each step:**
1. *Experimenting.* Every agent with *bᵢ* > 0.5 takes action B and observes the number of successes in 64 Bernoulli trials. Agents with *bᵢ* ≤ 0.5 take action A, which yields no information about B.
2. *Sharing.* Agents send their results to their neighbours in the network.
3. *Updating.* Each agent updates its credence by Bayes' rule on its own result and every result it receives, given the likelihood of the observed successes under each hypothesis.

**Correct and incorrect outcomes.** A credence above 0.5 favours the true hypothesis (B is better). An agent whose credence falls to 0.5 or below stops testing B, and can only recover through evidence from its neighbours.

**Run length.** Each simulation runs for 10,000 steps. Beliefs are recorded every 100 steps.
2. Agent types
4. Fact-checking mechanism
5. Ops used in the thesis
6. Networks
7. Simulation settings
8. Implementation correction
9. Data pipeline
10. Analysis
11. Reproducing the results
