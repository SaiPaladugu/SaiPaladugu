### Sai Paladugu

Machine Learning Engineer II at **Shopify** (Toronto), working on Campaign Autopilot: cross-channel ad bidding, budget recommendation, and low-latency Rust ML inference. Previously ML Research at **Valence Labs (Mila)** and **Recursion x NVIDIA**, plus ML roles at **Nokia** and **Cisco**.

- **Website & Demos:** [saipaladugu.com](https://saipaladugu.com) · [ConvAdBench Live Demo](https://saipaladugu.com/convad) · [ConvAdBench Writeup](https://saipaladugu.com/writing/convad-bench) · [Model Garden Writeup](https://saipaladugu.com/writing/model-garden)
- **HuggingFace:** [huggingface.co/paladugu](https://huggingface.co/paladugu) ([ConvAdBench Dataset](https://huggingface.co/datasets/paladugu/ConvAdBench) · [Sidecar Weights](https://huggingface.co/paladugu/convad-sidecar-weights))
- **Resume:** [saipaladugu.com/resume.pdf](https://saipaladugu.com/resume.pdf)
- **LinkedIn:** [linkedin.com/in/saipaladugu](https://linkedin.com/in/saipaladugu)
- **Focus:** Ads ML & DSIC Auctions, Budget Recommendation, Rust/ONNX Low-Latency Inference, Conformal Risk Control, LLM Evaluation, Pre-Registered Research Harnesses

#### Selected Work
- **[ConvAdBench](https://github.com/SaiPaladugu/convad-bench)** ([Writeup](https://saipaladugu.com/writing/convad-bench) · [Live Demo](https://saipaladugu.com/convad) · [HF Dataset](https://huggingface.co/datasets/paladugu/ConvAdBench) · [HF Weights](https://huggingface.co/paladugu/convad-sidecar-weights) · [Report](https://github.com/SaiPaladugu/convad-bench/blob/main/REPORT.md)): Clean-room conversational ad benchmark (3,216 multi-turn dialogues, 10K real-price Amazon ESCI SKUs, real WildChat-1M threads) and sub-50 ms ONNX/GGUF async sidecar (10.2 ms NO-AD p50, 48.7 ms AD p99, 0.0% PII leak) with Turn-16 KV prefix-cache crossover, finite-sample conformal LTT-FST, and a spam-proof DSIC mixed CPC/CPM auction (0/40K DSIC violations).
- **[Model Garden](https://saipaladugu.com/writing/model-garden):** Pre-registered quantitative evaluation harness (660+ logged experiments), six-way failure taxonomy, Monte Carlo permutation testing, bootstrap inference, and exchange-tape replay audits.
