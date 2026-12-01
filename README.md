# Aryan Misra

M.S. Artificial Intelligence and Machine Learning (expected May 2027) and B.S. Computer Science (December 2026), Virginia Commonwealth University.

I work on machine learning for audio, high-performance computing, and data science. I'm also a recording artist and producer, and I use tools I built myself to make my own music.

## Projects

| Project | What it is | Tech | Code |
|---|---|---|---|
| **AI for Music Production and Protection** (research) | 18 experiments on vocal tuning, beat alignment, and protecting music from AI training. Includes a learned perturbation that cut a genre classifier's accuracy from 49.9% to 28.9%, and a BiLSTM beat aligner. | PyTorch, SciPy, librosa | [ai-music-research](https://github.com/Aryan-Misra/ai-music-research) |
| **AI-Assisted Vocal Production Pipeline** | Tunes and times real multi-take vocals. A voice model trained on my own voice patches only the moments that tuning couldn't fix. | Python, Parselmouth/PSOLA, DTW, RVC | [vocal-production-pipeline](https://github.com/Aryan-Misra/vocal-production-pipeline) |
| **AI-Generated Harmony Arrangement** | Builds 4-part harmonies from a lead vocal. A dynamic program chooses the voicings, and each part is rendered in my own voice. | Python, dynamic programming | [vocal-production-pipeline/harmony-tools](https://github.com/Aryan-Misra/vocal-production-pipeline/tree/main/harmony-tools) |
| **Parallel Vocal Harmony Pipeline** | Parallel pitch tracking, DTW alignment and PSOLA. 71.8x faster on an H100 GPU and 11.2x faster on 28 CPU cores, with output bit-identical to the serial version. | C++, CUDA, OpenMP, MPI, Slurm | [hpds-parallel-harmony](https://github.com/Aryan-Misra/hpds-parallel-harmony) |
| **Spotify Song Popularity Prediction** | Leak-free nested cross-validation on 81K songs. Gradient boosting reached 0.85 ROC-AUC on a held-out test set. | pandas, scikit-learn, SciPy | [spotify-popularity-prediction](https://github.com/Aryan-Misra/spotify-popularity-prediction) |
| **GPU K-Nearest Neighbors** | Four CUDA kernel designs plus multi-GPU MPI, benchmarked on A100, H100 and V100 GPUs. A CPU version uses OpenMP and MPI. | CUDA, MPI, OpenMP | [knn-parallel-cuda](https://github.com/Aryan-Misra/knn-parallel-cuda) |

## Skills
Python, C/C++, CUDA, Java · PyTorch, scikit-learn, pandas, NumPy, SciPy · MPI, OpenMP, Slurm/HPC, Git, Linux, LaTeX · librosa, Praat/Parselmouth, pitch tracking, DTW, PSOLA · Ableton Live

[LinkedIn](https://www.linkedin.com/in/aryanmisra2004/) · [Music](https://beacons.ai/stoloboy)
