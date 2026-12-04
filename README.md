# Aryan Misra

M.S. Artificial Intelligence and Machine Learning (expected May 2027) and B.S. Computer Science (December 2026), Virginia Commonwealth University.

I work on machine learning, high-performance computing, data science, and quantitative finance. I'm also a recording artist and producer, and I use tools I built myself to make my own music.

## Projects

| Project | What it is | Tech | Code |
|---|---|---|---|
| **AI for Music Production and Protection** (research) | 18 experiments on vocal tuning, beat alignment, and protecting music from AI training. Includes a learned perturbation that cut a genre classifier's accuracy from 49.9% to 28.9%, and a BiLSTM beat aligner. | PyTorch, SciPy, librosa | [ai-music-research](https://github.com/Aryan-Misra/ai-music-research) |
| **AI-Assisted Vocal Production Pipeline** | Tunes and times real multi-take vocals. A voice model trained on my own voice patches only the moments that tuning couldn't fix. | Python, Parselmouth/PSOLA, DTW, RVC | [vocal-production-pipeline](https://github.com/Aryan-Misra/vocal-production-pipeline) |
| **AI-Generated Harmony Arrangement** | Builds 4-part harmonies from a lead vocal. A dynamic program chooses the voicings, and each part is rendered in my own voice. | Python, dynamic programming | [vocal-production-pipeline/harmony-tools](https://github.com/Aryan-Misra/vocal-production-pipeline/tree/main/harmony-tools) |
| **Parallel Vocal Harmony Pipeline** | Parallel pitch tracking, DTW alignment and PSOLA. 71.8x faster on an H100 GPU and 11.2x faster on 28 CPU cores, with output bit-identical to the serial version. | C++, CUDA, OpenMP, MPI, Slurm | [hpds-parallel-harmony](https://github.com/Aryan-Misra/hpds-parallel-harmony) |
| **Spotify Song Popularity Prediction** | Leak-free nested cross-validation on 81K songs. Gradient boosting reached 0.85 ROC-AUC on a held-out test set. | pandas, scikit-learn, SciPy | [spotify-popularity-prediction](https://github.com/Aryan-Misra/spotify-popularity-prediction) |
| **GPU K-Nearest Neighbors** | Four CUDA kernel designs plus multi-GPU MPI, benchmarked on A100, H100 and V100 GPUs. A CPU version uses OpenMP and MPI. | CUDA, MPI, OpenMP | [knn-parallel-cuda](https://github.com/Aryan-Misra/knn-parallel-cuda) |
| **GPU Monte Carlo Credit Portfolio Simulation** | Loss distribution of a 283K-loan credit portfolio (one-factor Gaussian copula) with four CUDA kernels. 2,074x faster than serial C++ and 189x faster than 16-thread OpenMP on an RTX 3060; matches closed-form expected loss and Vasicek 99.9% VaR. | C++, CUDA, OpenMP | [gpu-credit-portfolio-mc](https://github.com/Aryan-Misra/gpu-credit-portfolio-mc) |
| **Credit Risk Modeling and Loan Scoring** | Probability-of-default model on 589K Lending Club loans, trained on 2012–2014 and backtested on 2015: 0.691 AUC vs 0.679 for Lending Club's own sub-grade, with adverse-action reason codes and an unemployment stress test. | Python, scikit-learn, pandas | [credit-underwriting-backtest](https://github.com/Aryan-Misra/credit-underwriting-backtest) |
| **LLM Content Moderation Agent** | Qwen2.5-3B agent that decides allow, remove or escalate for spam and abuse. Evaluated offline on 800 held-out posts against a tuned classifier, with a confidence router that cut LLM calls 58%. | Python, PyTorch, Hugging Face Transformers | [llm-moderation-agent](https://github.com/Aryan-Misra/llm-moderation-agent) |
| **Financial Text Analytics** | Finance news sentiment classification (fine-tuned DistilRoBERTa, 0.909 macro-F1) and topic clustering of 6,000 CFPB credit card complaints. | Python, Hugging Face Transformers, scikit-learn | [financial-text-analytics](https://github.com/Aryan-Misra/financial-text-analytics) |

## Skills
Python, C/C++, CUDA, Java · PyTorch, Hugging Face Transformers, scikit-learn, pandas, NumPy, SciPy · MPI, OpenMP, Slurm/HPC, Git, Linux, LaTeX · librosa, Praat/Parselmouth, pitch tracking, DTW, PSOLA · Ableton Live

[LinkedIn](https://www.linkedin.com/in/aryanmisra2004/) · [Music](https://beacons.ai/stoloboy)
