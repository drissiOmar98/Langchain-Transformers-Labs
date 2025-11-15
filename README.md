# 🚀 LangChain + HuggingFace Transformers Interactive Notebook

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Colab](https://img.shields.io/badge/Google%20Colab-Yes-green)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

An **interactive NLP workflow** built with **LangChain** and **HuggingFace Transformers**.  
This notebook enables **text summarization** and **question answering** over the summary using GPU acceleration in Google Colab.

---

## 📖 Table of Contents

1. [About the Project](#-about-the-project)
2. [Features](#-features)
3. [Tech Stack](#-tech-stack)
4. [Getting Started](#-getting-started)
   - [Prerequisites](#-prerequisites)
   - [Installation](#-installation)
5. [Usage](#-usage)
   - [Step 1: HuggingFace Login](#-step-1-huggingface-login)
   - [Step 2: Check GPU](#-step-2-check-gpu)
 


---

## 🧐 About the Project

This notebook demonstrates how to **leverage LangChain with HuggingFace Transformers** to create a **modular, interactive NLP workflow**.  

Key objectives:

- Combine **multiple transformer models** in a single pipeline  
- Build **interactive summarization and QA workflows**  
- Leverage **GPU acceleration in Colab** for fast inference  
- Provide a **safe authentication flow** using `notebook_login()`  

This notebook is perfect for:

- Text summarization tasks  
- Extractive question answering  
- Exploring LangChain chains with HuggingFace models  
- Learning how to build interactive NLP applications  

---

## ✨ Features

- ✅ **Two-step text summarization**: main summarizer + refinement  
- ✅ **Interactive QA**: ask questions about summaries  
- ✅ **GPU acceleration**: fast inference in Colab  
- ✅ **Secure HuggingFace login**: `notebook_login()` hides your token  
- ✅ **Modular LangChain integration**: easy to extend and customize  

---

## 🛠️ Tech Stack

- **Python 3.10+**  
- **LangChain** for chaining prompts and pipelines  
- **HuggingFace Transformers** for pre-trained models  
- **Google Colab** for GPU acceleration  

**Main models used:**

| Task | Model |
|------|-------|
| Summarization (main) | facebook/bart-large-cnn |
| Summarization (refinement) | facebook/bart-large |
| Question Answering | deepset/roberta-base-squad2 |

---

## 🛠️ Getting Started

### 🔹 Prerequisites

- Python 3.10+  
- Google Colab (recommended for GPU)  
- HuggingFace account (to access models)  

---

### 💾 Installation

1. Create `requirements.txt`:

```txt
langchain
transformers
langchain-huggingface



