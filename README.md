# 🤖 NLP Chatbot using Hugging Face Transformers

> **Data Science Internship – February 2026 | Task 3: NLP Assignment**  
> Built a conversational AI chatbot powered by a pre-trained transformer model from Hugging Face.

---

## 📌 Project Overview

This project implements a **console-based conversational chatbot** using the `microsoft/DialoGPT-medium` model from the Hugging Face Model Hub. The chatbot accepts natural language input, generates meaningful responses using transformer-based text generation, and maintains multi-turn conversation history.

---

## 🧠 Model Used

| Property | Details |
|---|---|
| **Model** | `microsoft/DialoGPT-medium` |
| **Architecture** | GPT-2 (Decoder-only Transformer) |
| **Training Data** | 147M Reddit conversation threads |
| **Parameters** | ~345 Million |
| **Task** | Causal Language Modelling |
| **Source** | [Hugging Face Hub](https://huggingface.co/microsoft/DialoGPT-medium) |

---

## 🗂️ Project Structure

```
nlp-chatbot-huggingface/
│
├── NLP_Task3_Chatbot_HuggingFace.ipynb   # Main Jupyter Notebook
├── README.md                              # Project documentation
```

---

## Tech Stack

- **Language:** Python 3.x
- **Framework:** Hugging Face Transformers
- **Backend:** PyTorch
- **Model:** DialoGPT-medium
- **Environment:** Google Colab / Jupyter Notebook

---

## 🚀 How to Run

### Option 1: Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com)
2. Click **File → Upload Notebook**
3. Upload `NLP_Task3_Chatbot_HuggingFace.ipynb`
4. Run all cells with **Runtime → Run All**

### Option 2: Local (Jupyter Notebook)
```bash
# 1. Clone the repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

# 2. Install dependencies
pip install transformers torch jupyter

# 3. Launch Jupyter
jupyter notebook NLP_Task3_Chatbot_HuggingFace.ipynb
```

---

## 📦 Dependencies

```bash
pip install transformers torch
```

| Library | Purpose |
|---|---|
| `transformers` | Hugging Face model and tokenizer |
| `torch` | PyTorch backend for inference |

---

## 💬 Chatbot Pipeline

```
User Input
    ↓
Tokenization (AutoTokenizer)
    ↓
Append to Conversation History
    ↓
Model Inference (AutoModelForCausalLM)
    ↓
Decode Output Tokens
    ↓
Display Response
    ↓
Loop Until 'exit' or 'quit'
```

---

## 🧪 Sample Conversation

```
============================================================
AI CHATBOT  -  Powered by DialoGPT (Hugging Face)
============================================================
Chatbot: Hello! I am your AI assistant. How can I help you today?
------------------------------------------------------------

You: Hello
Chatbot: Hey! How's it going?

You: What do you like to do for fun?
Chatbot: I enjoy reading and talking to people like you!

You: That's awesome!
Chatbot: Thanks! You're pretty cool yourself.

You: exit
Chatbot: Thank you for chatting with me. Goodbye!
```

---

## 📚 Key Concepts Learned

- Transformer architecture and self-attention mechanism
- Loading pre-trained models from Hugging Face Model Hub
- Tokenization and token ID encoding/decoding
- Prompt-based text generation (causal language modelling)
- Multi-turn dialogue with conversation history
- Sampling strategies: Top-k, Top-p (nucleus), Temperature

---

## 🙏 Acknowledgements

- **Internship Provider:** [Innomatics Research Labs](https://www.innomatics.in)
- **Model:** Microsoft DialoGPT via [Hugging Face](https://huggingface.co)
- **Paper:** [DialoGPT: Large-Scale Generative Pre-training for Conversational Response Generation](https://arxiv.org/abs/1911.00536)

---

*Made with love as part of the Data Science Internship - February 2026*
