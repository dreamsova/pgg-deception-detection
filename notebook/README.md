# Notebook Guide

This directory contains the main research artifacts for the PGG project.

## Recommended reading order

1. `PGG_combined_final .ipynb`
2. `Public_goods_game_v7_final.ipynb`

## Notebook roles

### `PGG_combined_final .ipynb`

Use this notebook first.

It contains:

- the main narrative writeup
- the experimental summary
- key result tables and figures
- follow-on analysis connecting the experiment to deception detection, causal targeting, and policy learning

This is the best artifact for readers who want to understand the project without starting from raw simulation code.

### `Public_goods_game_v7_final.ipynb`

This notebook contains the GPT-backed simulation workflow.

It includes:

- persona definitions
- game setup and parameters
- monitoring and punishment logic
- condition execution
- plotting and analysis cells

Use this notebook if you want to inspect or rerun the core repeated PGG simulation.

## Running notes

- The simulation notebook requires `OPENAI_API_KEY`.
- Rerunning the full experiment can incur API cost.
- The combined notebook includes reported results and explanatory cells, so it is the easier artifact for reviewers and readers.

## Suggested interpretation

If you are visiting this repo from a startup, founder house, or AI agent evaluation context, the key lens is:

This project studies when agent language is informative, when it is strategically misleading, and why behavior-language alignment should be an explicit evaluation target.
