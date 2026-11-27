# Constraint-Guided Perplexity Permutation Search & Language-Model Evaluation Arena

An interactive natural language processing framework built with Python, PyTorch, Hugging Face Transformers (GPT-2), and Streamlit for evaluating and optimizing sentence permutations under structural constraints and perplexity scoring.

## Overview
Generating fluent, grammatically valid text while satisfying strict positional or lexical constraints is a core challenge in controlled text generation. This project implements a constraint-guided permutation search algorithm paired with causal language model perplexity scoring (GPT-2) and an interactive Streamlit evaluation arena to inspect, compare, and rank candidate outputs in real time.

## Key Features
* **Constraint-Guided Permutation Search:** Explores and filters word/token permutations while enforcing structural and lexical rules.
* **Perplexity-Based Fluency Scoring:** Evaluates candidate sequences using Hugging Face's pre-trained GPT-2 model in PyTorch to measure linguistic naturalness.
* **Interactive Evaluation Arena:** Streamlit web interface for testing custom inputs, adjusting constraints, and visualizing perplexity comparisons across candidate sentences.
* **Complete Research Documentation:** Includes the full B.Tech capstone technical report, published research paper, and publication verification records.

## Repository Structure
```text
├── Constraint-Guided-Sentence-Optimizer/   # Core Python modules and Streamlit application
├── Capstone_Report 1.pdf                   # B.Tech Capstone Project Technical Report
├── paper publication.pdf                   # Published Research Paper
├── paper publication img1.jpeg             # Publication Proof / Certificate 1
├── paper publication img2.jpeg             # Publication Proof / Certificate 2
├── requirements.txt                        # Python dependencies
└── README.md                               # Project documentation
