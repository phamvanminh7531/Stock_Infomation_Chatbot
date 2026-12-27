<div align="center">

# 💬 Stock Information Chatbot (Vietnamese NLP)

**Trợ lý ảo hỗ trợ tra cứu kiến thức & tư vấn đầu tư chứng khoán bằng Tiếng Việt (Django + Underthesea + SVM + Naive Bayes)**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-3.2.7-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![NLP](https://img.shields.io/badge/Vietnamese_NLP-Underthesea_1.3.3-00B4D8?style=for-the-badge)](https://github.com/undertheseanlp/underthesea)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-SVM_%2B_Naive_Bayes-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![YouTube](https://img.shields.io/badge/Demo-YouTube_(Unlisted)-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=F5RaIFWgQHs)

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>
  <strong>Tiếng Việt</strong> | <a href="./README.en.md">English</a>
</p>

</div>

---

## 🎬 Video Demo

[![Trợ lý ảo hỗ trợ tư vấn đầu tư tài chính - Natural Language Processing](https://img.youtube.com/vi/F5RaIFWgQHs/hqdefault.jpg)](https://www.youtube.com/watch?v=F5RaIFWgQHs)

**[▶ Xem video demo "Trợ lý ảo hỗ trợ tư vấn đầu tư tài chính - NLP" (18:32) trên YouTube](https://www.youtube.com/watch?v=F5RaIFWgQHs)** *(Video ở chế độ Không công khai / Unlisted — truy cập qua liên kết)*

---

## 📖 Giới thiệu

Ứng dụng web **Chatbot Tiếng Việt** hỗ trợ giải đáp các câu hỏi cơ bản về kiến thức chứng khoán và đầu tư tài chính. Dự án tự xây dựng pipeline **NLP truyền thống** (`CHATBOT_NLP_FINAL_CORE_V4/`) kết hợp giữa tách từ tiếng Việt (`underthesea`), phân loại dạng câu hỏi bằng **Linear SVM**, trích xuất từ khóa trọng tâm và truy xuất/dự đoán câu trả lời bằng **TF-IDF + Multinomial Naive Bayes**.

---

## 🧠 Kiến trúc Pipeline NLP

```mermaid
flowchart LR
    Q[Câu hỏi Tiếng Việt] --> P1[1. Tiền xử lý<br/>lowercase & lọc ký tự đặc biệt]
    P1 --> C[2. Phân loại dạng câu hỏi<br/>CountVectorizer + Linear SVM]
    C -->|what / why / how / how_many<br/>when / where / yes_no| A[3. Phân tích cấu trúc<br/>underthesea + stopword]
    A -->|Tách nhãn &lt;?&gt; và &lt;core&gt;| K[Từ khóa trọng tâm<br/>core_of_question]
    K --> T[4. Vector hóa<br/>CountVectorizer + TF-IDF]
    T --> NB[5. MultinomialNB Model<br/>theo từng loại câu hỏi]
    NB --> R[Câu trả lời JSON]
```

### Chi tiết từng bước
1. **Tiền xử lý (`re_processing.py`):** Chuyển chữ thường, loại bỏ dấu câu/ký tự đặc biệt; khi tách token sử dụng `underthesea.word_tokenize` và loại bỏ từ dừng từ `data/corpus/stopword.txt`.
2. **Phân loại câu hỏi (`question_classification.py`):** Dùng `CountVectorizer(binary=True)` + **`svm.SVC(kernel='linear')`** huấn luyện trên `data/question.json` để phân loại câu hỏi vào **8 nhãn** (`what`, `why`, `how`, `how_many`, `who`, `where`, `when`, `yes_no`).
3. **Phân tích cấu trúc & trích xuất từ khóa (`question_analysis.py`):** Đối chiếu các token với tập mẫu câu hỏi cùng loại; đánh dấu từ hỏi là `<?>` và từ nội dung là `<core>` để lấy `core_of_question`.
4. **Huấn luyện & dự đoán câu trả lời (`train_model.py`, `predict.py`):** Với mỗi loại câu hỏi, hệ thống xây dựng bộ **CountVectorizer + TfidfTransformer (`norm="l2"`)** và huấn luyện một mô hình **`MultinomialNB(alpha=0)`** riêng biệt từ `data/dataset.csv` (**166 cặp Hỏi–Đáp** thuộc 7 nhóm hoạt động: `how`, `how_many`, `what`, `when`, `where`, `why`, `yes_no`). Các file `.pickel` đã huấn luyện sẵn nằm trong `data/embedding/` và `data/model/`.
5. **Tiện ích hội thoại (`Web_chat_bost/reply_flu.py`):** Có sẵn các hàm xử lý hội thoại rule-based (lưu/gọi tên người dùng với so khớp mờ `difflib`, kiểm tra thời gian hiện tại và trạng thái giờ giao dịch thị trường).

---

## 🔌 Routes & API

| Phương thức | Endpoint | Mô tả |
| :-: | --- | --- |
| `GET` | `/` | Giao diện chat web (`templates/pages/home.html`) |
| `POST` | `/question/` | Nhận JSON `{"question": "<câu hỏi>"}` → trả JSON `{"reply": "<câu trả lời>", "hit": "hit"}` |

Ví dụ request:
```bash
curl -X POST http://127.0.0.1:8000/question/ \
  -H "Content-Type: application/json" \
  -d '{"question": "định nghĩa trái phiếu?"}'
```

---

## 🛠️ Công nghệ & Cấu trúc thư mục

- **Web:** Python, Django `3.2.7`
- **NLP & ML:** `underthesea 1.3.3`, `scikit-learn 0.24.1`, `pandas 1.3.3`, `numpy 1.19.5`, `scipy 1.7.1`, `joblib 1.0.1`, `matplotlib 3.4.3`

```text
Stock_Infomation_Chatbot/
├── CHATBOT_NLP_FINAL_CORE_V4/
│   ├── data/
│   │   ├── corpus/                   # Corpus & stopword tiếng Việt theo dạng câu hỏi
│   │   ├── embedding/                # CountVectorizer & TF-IDF đã huấn luyện (.pickel)
│   │   ├── model/                    # 7 mô hình MultinomialNB đã huấn luyện (.pickel)
│   │   ├── dataset.csv               # 166 cặp dữ liệu Hỏi–Đáp chứng khoán
│   │   └── question.json             # Mẫu câu hỏi cho 8 nhãn phân loại
│   ├── re_processing.py              # Tiền xử lý & tách từ tiếng Việt
│   ├── question_classification.py    # Phân loại dạng câu hỏi bằng Linear SVM
│   ├── question_analysis.py          # Trích xuất cấu trúc <?> và <core>
│   ├── create_update_dataset.py      # Tiện ích tạo/cập nhật dataset & hàm get_core
│   ├── train_model.py                # Huấn luyện embedding + Naive Bayes theo nhãn
│   └── predict.py                    # Entry point dự đoán câu trả lời
├── Web_chat_bost/
│   ├── views.py                      # Trang chủ & API POST /question/
│   ├── reply_flu.py                  # Các hàm hội thoại rule-based (tên, giờ, thị trường)
│   └── urls.py / settings.py
├── templates/pages/home.html         # Giao diện chatbot
├── static/                           # CSS/JS giao diện
├── requirements.txt
├── commands.txt
└── manage.py
```

---

## 🚀 Hướng dẫn cài đặt & chạy Local

### 1. Chạy Web Chatbot

```bash
git clone https://github.com/phamvanminh7531/Stock_Infomation_Chatbot.git
cd Stock_Infomation_Chatbot

python -m venv env
# Windows: env\Scripts\activate
# macOS / Linux: source env/bin/activate

pip install -r requirements.txt
python manage.py runserver
```

Truy cập `http://127.0.0.1:8000/`.

### 2. Huấn luyện lại mô hình sau khi bổ sung dữ liệu `dataset.csv`

```bash
python -m CHATBOT_NLP_FINAL_CORE_V4.train_model
```

---

## 🔭 Lưu ý & Hướng phát triển
- Trong `data/question.json` có nhãn `who`, nhưng `data/dataset.csv` hiện chưa có dữ liệu trả lời cho `who` (nếu dự đoán rơi vào nhãn này hệ thống sẽ fallback về `"tôi không biết"`).
- `MultinomialNB(alpha=0)` có thể gặp cảnh báo zero-probability với từ mới; nên đặt Laplace smoothing (`alpha=1.0` hoặc `0.1`) khi mở rộng dữ liệu.
- Có thể nâng cấp sang mô hình embedding ngữ nghĩa tiếng Việt (PhoBERT / Sentence Transformers) hoặc RAG/LLM để hiểu câu hỏi đa dạng và chính xác hơn.

---

<div align="center">
  Made with ❤️ by <strong>Phạm Văn Minh</strong> (FIRA - K22)
</div>
