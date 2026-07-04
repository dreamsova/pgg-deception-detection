# PGG Deception Detection
## Evaluating AI Agents by Behavior, Not Just Words

This project studies a core problem in AI agent evaluation: agents can sound reliable while behaving unreliably.

Using a repeated Public Goods Game (PGG) with LLM agents, the project tests when lightweight monitoring can sustain cooperation, when language-based oversight works, and where it breaks under strategic manipulation. The central finding is a style-vs-substance gap: cheap language signals can be useful, but deceptive agents may still produce normal-sounding, cooperative language while defecting.

This repo is best understood as the research substrate behind a broader product direction: evaluating AI agents by comparing what they say with what they actually do.

## Why this matters

As AI systems move from chat into action, polished language is no longer enough. We need ways to evaluate:

- whether an agent follows through on its stated plan
- whether confident language hides weak execution
- whether low-cost monitoring can catch failure before full supervision is required

This project explores those questions in a controlled multi-agent environment.

## At a glance

- repeated 4-player LLM Public Goods Game with pre-play chat
- 9 behavioral personas, including a cooperative-sounding Manipulator
- 11 algorithmic monitoring and enforcement mechanisms
- 15-round interactions with GPT-4.1-mini agents
- 1,350 reported round-level observations in the combined analysis notebook

## Research question

How should we design low-cost monitoring mechanisms that sustain cooperation among LLM agents, especially when agents can strategically manipulate language-based signals?

## Experimental setup

Each round:

1. Four agents receive 20 tokens each.
2. They chat before acting.
3. Each agent privately contributes 0-20 tokens to a shared pool.
4. The pool is multiplied and redistributed equally.
5. An institution may punish based on a monitoring rule.

The repo studies 11 monitoring and enforcement mechanisms across four families:

- Baselines: `never`, `always`, `random`, `heuristic`
- Language-based: `surprisal_only`, `adaptive`
- Behavioral: `contribution_gap`, `adaptive_adversarial`
- LLM-supervised: `llm_native`, `constitutional_ai`, `counterfactual`

The language monitor uses DistilGPT-2 negative log-likelihood as a cheap surprisal signal over agent chat.

## Key findings

- `surprisal_only` achieves 0.610 cooperation at 9.3% punishment exposure in the combined analysis, versus `always` at 0.603 cooperation and 100% exposure.
- Language-only monitoring is cost-efficient, but not robust to strategic masking.
- The Manipulator persona can sound cooperative while contributing little, creating a clean false-negative case for language-based oversight.
- Aggressive but genuinely cooperative agents can be over-flagged, revealing a style-vs-substance confound.
- The practical problem is not just whether punishment works. It is whether monitoring policies can target unreliable behavior without wasting intervention on the wrong agents.

## Mechanism design framing

Each enforcement regime can be interpreted as an algorithmic monitoring policy that trades off:

- social welfare
- intervention cost
- strategic manipulation risk

In that sense, the project is not only a game simulation. It is a study of how to sustain cooperation under imperfect, manipulable signals.

## From research to product

This repo motivates a product direction called AgentEval.

The bridge is straightforward:

- the PGG environment exposes a real failure mode in agent evaluation
- deceptive agents can produce fluent, reassuring language while behaving unreliably
- therefore evaluation should compare behavior against language, not trust language alone

That product thesis becomes:

> Evaluate whether an AI agent's behavior matches its language.

See [docs/research-to-product.md](./docs/research-to-product.md) for the startup-facing framing.

## Repository guide

- [notebook/PGG_combined_final .ipynb](./notebook/PGG_combined_final%20.ipynb): main read-first artifact with combined writeup, analysis, figures, and product-relevant framing
- [notebook/Public_goods_game_v7_final.ipynb](./notebook/Public_goods_game_v7_final.ipynb): simulation notebook for the GPT-backed repeated PGG experiment
- [notebook/README.md](./notebook/README.md): notebook-specific guidance and usage notes

## Quick start

### 1. Install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Set your API key

```bash
export OPENAI_API_KEY=your_key_here
```

### 3. Open the notebooks

```bash
jupyter notebook
```

Recommended reading order:

1. `notebook/PGG_combined_final .ipynb`
2. `notebook/Public_goods_game_v7_final.ipynb`

## Notes on reproducibility

- The combined notebook is the best place to understand the full narrative and reported results.
- The simulation notebook requires OpenAI API access to rerun GPT-backed experiments.
- Some headline numbers are presented from the recorded analysis notebook rather than regenerated from scratch on every open.

## What this repo is and is not

This repo is:

- a controlled research environment for studying cooperation, monitoring, and deception in LLM agents
- a strong research backstory for an agent reliability product

This repo is not yet:

- a production evaluation platform
- a full observability system
- a finished theoretical mechanism-design paper

## Requirements

Main dependencies are listed in [requirements.txt](./requirements.txt):

- `openai`
- `sentence-transformers`
- `torch`
- `transformers`
- `scikit-learn`
- `statsmodels`
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scipy`

## Summary

The most important takeaway is simple:

LLM agents can look aligned in language while failing in behavior. This repo demonstrates that failure mode in a controlled setting and motivates building evaluation tools that score behavior-language alignment directly.
