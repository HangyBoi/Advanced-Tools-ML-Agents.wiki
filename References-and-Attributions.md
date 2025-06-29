### **References and Attributions**

This project was built upon a foundation of established academic research, official documentation, and powerful development tools. This page provides attribution to these essential resources.

### **Academic & Technical References**

*   **Ng, A. Y., Harada, D., & Russell, S. (1999). *Policy invariance under reward transformations: Theory and application to reward shaping*.** In *Proceedings of the 16th International Conference on Machine Learning (ICML '99)*.
    *   *Contribution:* This foundational paper provided the academic context for using **reward shaping** to guide agent learning. The design of the Competing Aggressive and Conservative reward functions is a practical application of the principles described in this work.

*   **Unity Technologies. (2023). *ML-Agents Toolkit Documentation*.** Retrieved from `https://github.com/Unity-Technologies/ml-agents/tree/develop/docs`.
    *   *Contribution:* The official documentation was a critical resource used throughout the project to ensure adherence to best practices for environment design, agent perception, hyperparameter tuning (PPO), and the implementation of curriculum learning.

### **Core Technologies & Frameworks**

*   **Unity Engine (2021.3 LTS):** The core 3D engine and integrated development environment (IDE) used to build and run the simulation.
*   **Unity ML-Agents Toolkit:** The essential framework that provided the API for agent-environment interaction and connected the simulation to the Python-based training algorithms.
*   **Python 3:** The language used for the reinforcement learning training process.
*   **TensorFlow:** The underlying deep learning library used by ML-Agents to train the neural network models.
*   **TensorBoard:** The visualization toolkit used to monitor and analyze training metrics in real-time, which was crucial for debugging agent behavior and evaluating results.

### **Development & AI Assistance**

*   **GitHub Copilot:** Used as an in-editor code completion tool within Visual Studio Code.
    *   *Contribution:* Assisted in generating boilerplate code, writing C# and Python docstrings/comments, and accelerating the implementation of standard programming patterns.

*   **ChatGPT (OpenAI):** Utilized as a writing partner, data analyst, and debugging assistant throughout the project lifecycle.
    *   *Contribution:* This included refining the structure and language of the final report, generating Python scripts for data visualization (Matplotlib box plots), providing detailed explanations of complex concepts (e.g., Policy Loss), and suggesting code corrections and architectural improvements.

### **Project Foundation & Assets**

*   **Unity ML-Agents: Hummingbirds Tutorial:** The foundational project structure, including the 3D model for the hummingbird, flower prefabs, and the initial physics-based flight mechanics, was adapted from the official Unity tutorial. This project extends that foundation by introducing a competitive multi-agent environment, curriculum learning, and a comparative analysis of custom reward strategies.