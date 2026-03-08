# Self-Evolving Car Simulation
### Genetic Algorithm + Reinforcement Learning | Python

A simulation where cars learn to navigate a road autonomously through continuous evolution. Each generation of cars improves on the last — with no human intervention — by combining genetic algorithms with reinforcement learning to mutate and select the best-performing traits.

---

## How It Works

**Genetic Algorithm**
Each car is represented as a set of "genes" — parameters that define its behavior (speed control, steering decisions, reaction to obstacles). An initial population of cars is spawned with randomized genes and set loose on the track.

**Reinforcement Learning as the Mutation Engine**
Rather than random mutation, reinforcement learning is used to guide how genes evolve between generations. Cars that perform better (travel further, stay on road longer) produce offspring with targeted mutations — steering evolution toward improvement rather than random chance.

**Selection & Evolution Loop**
1. Population of cars runs simultaneously on the track
2. Each car is scored based on distance traveled and road adherence
3. Top performers are selected as parents for the next generation
4. RL-guided mutation is applied to their genes
5. New generation is spawned — repeat indefinitely

The result: cars that start driving randomly and progressively learn to navigate the road better with each generation, with no hard-coded driving rules.

---

## Tech Stack

- **Language:** Python
- **Algorithms:** Genetic Algorithm, Reinforcement Learning (Q-learning / Policy Gradients)
- **Simulation:** Pygame / custom physics engine
- **ML:** Custom evolutionary pipeline

---

## Key Concepts Demonstrated

- Evolutionary computation and population-based optimization
- Reinforcement learning as a mutation strategy (hybrid approach)
- Fitness function design for autonomous behavior
- Emergent behavior from simple rules — no explicit driving logic

---

## Results

Cars demonstrate measurable improvement across generations — early generations crash quickly while later generations navigate the track smoothly, having evolved effective driving strategies purely through selection pressure.