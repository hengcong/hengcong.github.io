---
layout: page
title: Human-in-the-Loop Reinforcement Learning
description: Learning stable driving policies from human interventions and preferences in CARLA (2024 – 2025)
importance: 2
category: research
---

This project develops reinforcement-learning-from-human-feedback methods for automated driving policy optimization in CARLA, using human interventions and preference signals to improve policy learning and stability.

- **Auxiliary expert network.** Introduced an auxiliary expert network and a similarity-based policy constraint to stabilize exploration while retaining learning flexibility.
- **Fast–slow updates.** Developed a fast–slow update architecture that combines temporal-difference learning, proxy-value learning from human feedback, and similarity regularization.
- **Results.** Experiments demonstrated reduced takeover rates, faster convergence, and improved driving stability.

Related publications: Control Engineering Practice 2025 and American Control Conference 2025. See the [publications]({{ '/publications/' | relative_url }}) page.
