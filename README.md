# Semantic Merge Conflict Resolver

## Concept
A tool that goes beyond traditional text-based git merge. When a conflict occurs, an AI agent tokenizes the code and uses LCS to find semantic similarities, automatically merging non-breaking changes.

## CS Core Focus
- **Dynamic Programming (LCS)**: Finding the Longest Common Subsequence between two arrays of tokens (or characters) to understand structurally what remained the same.

## Architecture
- **Backend (Node/Express)**: Tokenizes input code and runs the DP LCS algorithm.
- **Agent Logic**: Decides whether a conflict can be auto-resolved based on similarity thresholds, or if it requires human intervention.
- **Frontend (React)**: A split-pane diff viewer that highlights semantic changes instead of just line changes.
