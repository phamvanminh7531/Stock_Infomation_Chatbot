<div align="center">

# 💬 Stock Information Chatbot (Vietnamese NLP)

**Vietnamese Financial & Stock Investment Q&A Chatbot (Django + Underthesea + SVM + Naive Bayes)**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-3.2.7-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![NLP](https://img.shields.io/badge/Vietnamese_NLP-Underthesea_1.3.3-00B4D8?style=for-the-badge)](https://github.com/undertheseanlp/underthesea)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-SVM_%2B_Naive_Bayes-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![YouTube](https://img.shields.io/badge/Demo-YouTube_(Unlisted)-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=F5RaIFWgQHs)

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>
  <a href="./README.md">Tiếng Việt</a> | <strong>English</strong>
</p>

</div>

---

## 🎬 Video Demo

[![Trợ lý ảo hỗ trợ tư vấn đầu tư tài chính - Natural Language Processing](https://img.youtube.com/vi/F5RaIFWgQHs/hqdefault.jpg)](https://www.youtube.com/watch?v=F5RaIFWgQHs)

**[▶ Watch the demo video (18:32) on YouTube](https://www.youtube.com/watch?v=F5RaIFWgQHs)** *(Unlisted — accessible via direct link)*

---

## 📖 Overview

A **Vietnamese NLP web chatbot** that answers foundational stock-market and financial-investment questions. The custom NLP core (`CHATBOT_NLP_FINAL_CORE_V4/`) combines Vietnamese word segmentation (`underthesea`), question-type classification with **Linear SVM**, keyword core extraction, and **TF-IDF + Multinomial Naive Bayes** answer prediction.

---

## 🧠 NLP Pipeline Architecture

```mermaid
flowchart LR
    Q[Vietnamese Question] --> P1[1. Preprocessing<br/>lowercase & strip punctuation]
    P1 --> C[2. Question Classification<br/>CountVectorizer + Linear SVM]
    C -->|what / why / how / how_many<br/>when / where / yes_no| A[3. Structure Analysis<br/>underthesea + stopwords]
    A -->|Tag &lt;?&gt; and &lt;core&gt;| K[Extracted Keywords<br/>core_of_question]
    K --> T[4. Vectorization<br/>CountVectorizer + TF-IDF]
    T --> NB[5. Per-type MultinomialNB<br/>Model Prediction]
    NB --> R[JSON Reply]
```

### Pipeline Stages
1. **Preprocessing (`re_processing.py`):** Lowercases text and removes special characters; tokenizes Vietnamese phrases using `underthesea.word_tokenize` and filters stopwords from `data/corpus/stopword.txt`.
2. **Question Classification (`question_classification.py`):** Fits a binary `CountVectorizer` + **`svm.SVC(kernel='linear')`** on `data/question.json` to classify queries into **8 question types** (`what`, `why`, `how`, `how_many`, `who`, `where`, `when`, `yes_no`).
3. **Structure Analysis & Core Extraction (`question_analysis.py`):** Tags pattern words as `<?>` and domain tokens as `<core>` to produce `core_of_question`.
4. **Answer Training & Inference (`train_model.py`, `predict.py`):** Builds a dedicated **CountVectorizer + TfidfTransformer (`norm="l2"`)** and **`MultinomialNB(alpha=0)`** model per question type from `data/dataset.csv` (**166 Q&A records** across 7 active classes: `how`, `how_many`, `what`, `when`, `where`, `why`, `yes_no`). Pre-trained `.pickel` artifacts live under `data/embedding/` and `data/model/`.
5. **Rule-based Helpers (`Web_chat_bost/reply_flu.py`):** Includes conversational handlers (remembering the user's name via `difflib` fuzzy matching, current time lookup, and market opening-hours checks).

---

## 🔌 Routes & API

| Method | Endpoint | Description |
| :-: | --- | --- |
| `GET` | `/` | Web chat interface (`templates/pages/home.html`) |
| `POST` | `/question/` | Accepts JSON `{"question": "<query>"}` → returns JSON `{"reply": "<answer>", "hit": "hit"}` |

Sample request:
```bash
curl -X POST http://127.0.0.1:8000/question/ \
  -H "Content-Type: application/json" \
  -d '{"question": "định nghĩa trái phiếu?"}'
```

---

## 🛠️ Tech Stack & Project Structure

- **Web:** Python, Django `3.2.7`
- **NLP & ML:** `underthesea 1.3.3`, `scikit-learn 0.24.1`, `pandas 1.3.3`, `numpy 1.19.5`, `scipy 1.7.1`, `joblib 1.0.1`, `matplotlib 3.4.3`

```text
Stock_Infomation_Chatbot/
├── CHATBOT_NLP_FINAL_CORE_V4/
│   ├── data/
│   │   ├── corpus/                   # Vietnamese corpora & stopwords per question type
│   │   ├── embedding/                # Serialized CountVectorizer & TF-IDF (.pickel)
│   │   ├── model/                    # 7 trained MultinomialNB models (.pickel)
│   │   ├── dataset.csv               # 166 stock Q&A records
│   │   └── question.json             # Question patterns for 8 intent classes
│   ├── re_processing.py              # Text cleaning & Vietnamese tokenization
│   ├── question_classification.py    # Linear SVM question-type classifier
│   ├── question_analysis.py          # <?> / <core> structure extraction
│   ├── create_update_dataset.py      # Dataset utility & get_core helper
│   ├── train_model.py                # Trains TF-IDF + MultinomialNB per class
│   └── predict.py                    # Prediction entry point
├── Web_chat_bost/
│   ├── views.py                      # Home page & POST /question/ endpoint
│   ├── reply_flu.py                  # Rule-based conversational handlers
│   └── urls.py / settings.py
├── templates/pages/home.html         # Chat UI template
├── static/                           # Frontend CSS/JS assets
├── requirements.txt
├── commands.txt
└── manage.py
```

---

## 🚀 Local Setup

### 1. Run the Chatbot Web App

```bash
git clone https://github.com/phamvanminh7531/Stock_Infomation_Chatbot.git
cd Stock_Infomation_Chatbot

python -m venv env
# Windows: env\Scripts\activate
# macOS / Linux: source env/bin/activate

pip install -r requirements.txt
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

### 2. Retrain Models After Updating `dataset.csv`

```bash
python -m CHATBOT_NLP_FINAL_CORE_V4.train_model
```

---

## 🔭 Notes & Future Improvements
- `data/question.json` defines the `who` class, but `data/dataset.csv` currently lacks training rows for it (such queries fall back to `"tôi không biết"`).
- `MultinomialNB(alpha=0)` disables smoothing; consider setting Laplace smoothing (`alpha=1.0` or `0.1`) when expanding the dataset.
- Future upgrades could adopt Vietnamese semantic embeddings (PhoBERT / Sentence Transformers) or a RAG/LLM pipeline.

---

<div align="center">
  Made with ❤️ by <strong>Pham Van Minh</strong> (FIRA - K22)
</div>
