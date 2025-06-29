
![Home Image](https://github.com/user-attachments/assets/36cd0d99-8dc5-4b9a-bfb6-2fea318ea796)
# Project Report: Competitive Hummingbird Simulation

This project investigates **emergent behaviors** in a **competitive multi-agent environment**. Building upon the foundational concepts of the official Unity ML-Agents: Hummingbirds tutorial, I developed a simulation where multiple hummingbird agents, controlled by separate neural networks, must manage their energy to survive. The core of this investigation lies in the design and comparison of two distinct reward strategies: an **`Aggressive`** strategy that incentivizes rapid, high-risk nectar acquisition and a **`Conservative`** strategy that promotes slower, energy-efficient movement.

To ensure the agents could learn these complex behaviors, the project leverages a **curriculum learning** system. This system progressively increases the environmental difficulty across three lessons, acting as "training wheels" that are gradually removed as the agents gain proficiency. Key performance metrics—including survival time, total nectar obtained, and energy efficiency—were tracked to provide a quantitative evaluation of each strategy's effectiveness.

The findings from multiple training runs consistently demonstrate that the **`Aggressive`** strategy, with its **strong, short-range proximity reward**, _significantly outperformed_ the **`Conservative`** strategy. This success is attributed to the reward function creating a higher probability of discovering the critical nectar-drinking behavior. This project successfully showcases how _nuanced reward shaping_ is a critical tool for guiding agent learning and can lead to vastly different and predictable strategic outcomes in a complex reinforcement learning problem.

---

## Report Sections

*   **[[Prototype and Implementation]]**
*   **[[Evaluation and Results]]**
*   **[[Discussion and Justification]]**