# 🧠 A Framework for Generalized Knowledge Distillation in NLP

This repository serves as a **unified hub** for our research on **Generalized Knowledge Distillation (KD)** in Natural Language Processing (NLP).  
It integrates multiple downstream tasks — **Text Summarization**, **Sentiment Analysis**, and **Text Classification** — under a common KD framework.

---

## 📘 Overview

Knowledge Distillation (KD) enables transferring knowledge from large, high-capacity **teacher models** to smaller, more efficient **student models**.  
This framework generalizes that concept across diverse NLP tasks, promoting both **performance consistency** and **computational efficiency**.

Our goal is to provide:
- A **task-agnostic KD pipeline** for NLP.
- A **modular structure** for easy extension to new tasks.
- A foundation for **comparative KD analysis** across model architectures.

---

## 🧩 Included Modules

| Task | Repository | Description |
|------|-------------|--------------|
| 🏷️ Text Classification | [KD-Text-Classification](https://github.com/Abishethvarman/KD-Text-Classification) | Implements KD for multi-class text classification tasks. |
| 💬 Sentiment Analysis | [KD-Sentiment-Analysis](https://github.com/Abishethvarman/KD-Sentiment-Analysis) | Applies KD for binary and multi-class sentiment datasets. |
| 🧾 Text Summarization | [KD-Text-Summarization](https://github.com/Abishethvarman/KD-Text-Summarization) | Distills knowledge for abstractive and extractive summarization. |

---

## ⚙️ Installation

You can clone this main repository and initialize all submodules:

```bash
# Clone the main repository
git clone https://github.com/Abishethvarman/Generalized-KD-NLP.git
cd Generalized-KD-NLP

# Initialize and update submodules
git submodule update --init --recursive
