
# Japanese - Vietnamese Restaurant Ordering Chatbot  
## LLM + RAG + Cross-Encoder Reranker  

**Course:** Natural Language Processing (CO3085)  
**Student:** Chu Minh Tâm – 2213009  
**Advisor:** MSc. Võ Thanh Hùng  

A fully functional Vietnamese/Japanese restaurant chatbot using Retrieval-Augmented Generation (RAG) with a lightweight LLM and a cross-encoder reranker. The system understands natural Vietnamese queries and provides accurate, context-aware responses based on a real menu.

**Repository:** https://github.com/jncmtam/chatbot-nlp-assingment.git  
**Run instantly on Google Colab (no installation required):**  
https://colab.research.google.com/drive/1CQi6_5B1pG96To6kbQsgJuIN0Tbs1aU7?usp=sharing  

### Key Features
- Lightweight open-source LLM: **Qwen2.5-3B-Instruct** (runs on laptop/Colab)  
- Full Vietnamese comprehension and natural responses  
- RAG pipeline with **FAISS** + **BGE-m3** embeddings  
- **BGE-Reranker-v2-m3** cross-encoder for better relevance  
- Interactive chat + batch evaluation mode  
- Automatic metrics: F1, BLEU, ROUGE-L  

### Project Structure
```
.
├── Chatbot_NLP_2213009.ipynb     ← Main notebook (run everything here)
├── requirements.txt              ← Required packages
├── data/
│   └── menu.json                 ← Menu with 30 dishes (Japanese)
├── input/
│   ├── queries.txt               ← 30 user questions
│   └── answers.txt               ← Ground-truth answers
└── output/                       ← Auto-generated results
```

### How to Run Locally (Windows & macOS) 

1. **Download the project**
   ```bash
   git clone https://github.com/jncmtam/chatbot-nlp-assingment.git
   cd food-chatbot
   ```
   (or download & extract the ZIP)

2. **Create a virtual environment**
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Start Jupyter**
   ```bash
   jupyter notebook
   # or
   jupyter lab
   ```

5. **Open the notebook** → click **Chatbot_NLP_2213009.ipynb**  
   Run cells sequentially (Shift + Enter) → the chatbot is ready!

### Models Used
| Component   | Model                          | Size     | Link                                                      |
|-------------|--------------------------------|----------|-----------------------------------------------------------|
| LLM         | Qwen2.5-3B-Instruct            | ~6 GB    | https://huggingface.co/Qwen/Qwen2.5-3B-Instruct          |
| Embedding   | BAAI/bge-m3                    | 1024-dim | https://huggingface.co/BAAI/bge-m3                       |
| Reranker    | BAAI/bge-reranker-v2-m3        | ~2 GB    | https://huggingface.co/BAAI/bge-reranker-v2-m3           |

All models are downloaded automatically on first run and cached.

### Sample Interaction
```
Q: Gyudon giá bao nhiêu ạ?
A: Gyudon – Cơm Thịt Bò Nhật giá 165.000 VNĐ. Món gồm hành tây, trứng gà ta và dưa chua đỏ Shiba.

Q: Takoyaki một phần mấy viên?
A: Takoyaki gồm 8 viên, giá 85.000 VNĐ. Bạn muốn đặt không ạ?

Q: Tổng tiền hiện tại là bao nhiêu?
A: Đơn hàng hiện tại:  
• 1 Gyudon → 165.000 VNĐ  
• 1 Takoyaki → 85.000 VNĐ  
Tổng cộng: 250.000 VNĐ ạ.
```

Thank you for reviewing my project!  
If anything doesn’t work, just let me know – I’ll fix it immediately.  
