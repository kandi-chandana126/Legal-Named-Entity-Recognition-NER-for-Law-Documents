# ⚖️ Legal Document Named Entity Recognition (NER) using DistilBERT

## 📌 Overview
**Named Entity Recognition (NER)** is a core Natural Language Processing (NLP) technique used to identify and classify key pieces of information from unstructured text.  
In the legal domain, NER plays a vital role in automatically extracting important details from **case files**, **contracts**, and **judgments**.

This project focuses on detecting the following entities from legal documents:
- 🧑 **PERSON** → Names of individuals involved (lawyers, judges, plaintiffs, defendants)
- 🏛 **ORG** → Legal and organizational entities (law firms, courts, government bodies)
- 📅 **DATE** → Dates relevant to legal proceedings (filings, hearings, judgments)
- 📜 **PROVISION** → References to legal sections, clauses, acts, and statutory codes

---

## 🎯 Objective
The aim is to automate legal information extraction to:
- Speed up **legal research**
- Enhance **document processing efficiency**
- Improve **compliance monitoring**
- Support **AI-powered legal assistants**

---

## 📊 Dataset
- **Source:** Legal documents dataset (custom or public legal corpus)
- **Format:** Labeled dataset in token-level NER format (e.g., CoNLL or JSON)
- **Entity Labels:** `PERSON`, `ORG`, `DATE`, `PROVISION`, `O` (other)

---

## 🧠 Model
We use the **DistilBERT** transformer model from Hugging Face, fine-tuned for legal entity recognition.

**Why DistilBERT?**
- Lightweight yet high-performing
- Faster training and inference
- Suitable for real-time legal applications

---

## ⚙️ Workflow
1. **Data Preprocessing** 🧹  
   - Convert dataset to token-label format  
   - Remove irrelevant symbols & normalize text  
   - Tokenize using BERT tokenizer  

2. **Model Training** 🤖  
   - Fine-tune DistilBERT for token classification  
   - Use `AdamW` optimizer with learning rate scheduling  

3. **Prediction** 📈  
   - Input a legal statement → Get extracted entities with labels

---

## 🚀 Installation & Usage
```bash
# Clone repository
git clone https://github.com/yourusername/legal-ner-distilbert.git
cd legal-ner-distilbert

# Install dependencies
pip install -r requirements.txt

# Train the model
python train_ner.py

# Run inference
python predict_ner.py --text "The case was filed on 12 March 2022 by John Doe against XYZ Law Firm under Section 420 IPC."

