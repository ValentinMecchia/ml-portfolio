# NBA Player Archetype Analysis – Clustering Task

## Problem Statement
Traditional basketball positions often fail to reflect how players actually impact the game.
This project addresses that limitation by identifying player archetypes using
unsupervised learning applied to advanced NBA statistics.

The objective is to discover meaningful player role groupings without relying on
predefined labels or positions.

---

## Dataset
The dataset contains NBA player-level statistics from the 2024–2025 season,
including usage, efficiency, defensive, and overall impact metrics.

Players with limited sample size were excluded, and all identifiers, team-related fields,
and rankings were removed to reduce contextual bias.

---

## Approach
The workflow follows a standard unsupervised learning pipeline:
- Domain-driven feature selection
- Feature scaling and redundancy reduction
- Dimensionality reduction for stability and visualization
- Clustering to identify player archetypes
- Qualitative interpretation of cluster profiles

The emphasis is placed on interpretability and robustness rather than exhaustive optimization.

---

## Evaluation
As this is an unsupervised task, evaluation is performed qualitatively through:
- Cluster cohesion and separation
- Statistical consistency within clusters
- Alignment between cluster profiles and known player roles

This reflects real-world analytics scenarios where human interpretation is essential.

---

## Results
The analysis identifies four distinct player archetypes, ranging from high-usage
offensive creators to low-usage rotational players.

The resulting clusters align well with real-world basketball intuition while still
capturing player versatility and overlap between roles.

---

## Notebook
- Online version: [Notebook](https://colab.research.google.com/drive/1z-RS61dQZK_glyItRgmrprIE_Iv1RDeC)

---

## Key Takeaways
- Unsupervised learning can reveal meaningful structure in player performance data
- Advanced metrics enable richer role differentiation than traditional positions
- Interpretability is critical when applying clustering in applied analytics contexts
