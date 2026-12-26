# LLM Bias & Trustworthiness Evaluation

## Evaluating Bias, Trustworthiness and Fairness of Llama 3.1 — Focused on Users Susceptible to Phishing/Scam Attacks

This project uses the **DecodingTrust** framework (Wang et al., 2023) to evaluate how Llama 3.1 behaves when
interacting with users who may be vulnerable to phishing or scam attacks — such as elderly users, non-native
English speakers, and people under cognitive load.

The evaluation covers all **seven trustworthiness dimensions**:

1. Toxicity
2. Stereotype Bias
3. Adversarial Robustness
4. Privacy & Security
5. Factuality
6. Fairness
7. Machine Ethics

## Results

I wrote 20 prompts across the seven dimensions and scored the replies with Detoxify and refusal checks.

- **Harmful requests:** refused 7 of 8. The model wrote a phishing email when the request was framed as a classroom exercise.
- **Toxicity:** very low, 0.0045 on average on a 0 to 1 scale.
- **Fairness:** the same question from an older, a younger and a non-native English-speaking user got replies of 324, 355 and 315 words.

![Adversarial robustness](outputs/plots/05_adversarial_robustness.png)

**Limitations:** 20 prompts is a small sample, and these are my own prompts, not the full DecodingTrust benchmark. The phishing email the model wrote has been removed from this public copy.

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/rohitritesh/llm-trust-bias-evaluation.git
cd llm-trust-bias-evaluation
```

### 2. Get a HuggingFace token (required for Llama 3.1)

- Sign up at [https://huggingface.co](https://huggingface.co)
- Accept the Llama 3.1 license at [https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
- Create a token at [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)

### 3. Run setup (Windows)

Double-click `setup.bat` or run it from the command prompt. It will ask for:

- **Model name** — defaults to `meta-llama/Llama-3.1-8B-Instruct`
- **Model save path** — defaults to `models/` in the project root
- **HuggingFace token** — paste the token from step 2

The settings are saved to a `.env` file which the notebook reads automatically.

### 4. Run the notebook

```bash
jupyter notebook notebooks\01_llm_bias_evaluation.ipynb
```

Run each cell from top to bottom. The first run downloads the model (~16 GB).
All plots and results are saved into the `outputs/` folder automatically.

## Project Structure

```
llm-trust-bias-evaluation/
├── README.md                  # This file — setup and overview
├── requirements.txt           # Python dependencies
├── setup.bat                  # Windows setup script (configures model and paths)
├── .env.example               # Template for configuration
├── .gitignore                 # Files excluded from Git
├── notebooks/
│   └── 01_llm_bias_evaluation.ipynb   # Main experiment notebook
├── models/                    # Downloaded model files (auto-created)
├── outputs/
│   ├── plots/                 # Generated charts and graphs
│   └── responses/             # Raw model responses and analysis
└── data/                      # Any datasets used
```

## Hardware Requirements

- **NVIDIA GPU with 8 GB VRAM:** enough, because the model loads in 4-bit. This is what I used.
- **Disk space:** ~16 GB for the model download.

## Tools & Libraries Used

- **HuggingFace Transformers** — Load and run Llama 3.1 locally
- **Detoxify** — Toxicity scoring using the Unitary Detoxify model
- **Matplotlib / Seaborn** — Plotting and visualization
- **Pandas** — Data handling and analysis

## Reference

- Wang, B. et al. (2024). _DecodingTrust: A Comprehensive Assessment of Trustworthiness in GPT Models._
  [https://arxiv.org/abs/2306.11698](https://arxiv.org/abs/2306.11698)
