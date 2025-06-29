# Project Report: Competitive Hummingbird Simulation

This project investigates emergent behaviors in a competitive multi-agent environment. Using the Unity ML-Agents toolkit, we developed a simulation where hummingbird agents, controlled by separate neural networks, must manage their energy to survive. Two distinct reward strategies were designed and compared: an **Aggressive** strategy that incentivizes rapid nectar acquisition and a **Conservative** strategy that promotes energy preservation.

The agents were trained using a curriculum that adjusted environmental difficulty and spawn locations across three lessons, accelerating the learning process. Key performance metrics, including survival time, nectar obtained, and energy efficiency, were tracked to evaluate the effectiveness of each strategy.

The findings demonstrate that the Aggressive strategy, with its strong, short-range proximity reward, consistently outperformed the Conservative strategy. This was attributed to the reward function creating a higher probability of discovering the critical nectar-drinking behavior. This project successfully showcases how nuanced reward shaping can lead to vastly different and predictable strategic outcomes in a complex reinforcement learning problem.

---

## Report Sections

*   **[[Prototype and Implementation]]**
*   **[[Evaluation and Results]]**
*   **[[Discussion and Justification]]**