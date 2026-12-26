# 🩺 MediQuery AI – Medical Health Assistant

**MediQuery AI** is an AI-powered Medical Health Assistant designed to provide informative and structured responses to healthcare-related questions. It uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from medical PDF documents and generate context-aware answers using Google Gemini.

🌐 **Live Demo:** https://mediqueryai-x8pbpy2nrcxedczbu2ovyf.streamlit.app/

## 🚀 Features

- **AI-Powered Responses:** Uses Google Gemini to generate clear and informative answers.
- **RAG-Based Architecture:** Retrieves relevant information from medical documents using FAISS.
- **PDF Knowledge Base:** Uses medical PDF documents as a primary knowledge source.
- **Semantic Search:** Uses Hugging Face sentence-transformer embeddings to find relevant information.
- **Interactive Chat Interface:** Built with Streamlit for an easy-to-use experience.
- **Medical-Focused Assistance:** Designed for healthcare, diseases, symptoms, nutrition, and general medical information.
- **Source Context:** Displays retrieved source documents alongside generated responses.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| LangChain | RAG pipeline and LLM integration |
| Google Gemini | AI response generation |
| Hugging Face | Text embeddings |
| FAISS | Vector database and similarity search |
| PyPDF | PDF document processing |

## ⚙️ How It Works

1. **Document Loading:** Medical PDF documents are loaded into the system.
2. **Text Splitting:** Documents are divided into smaller text chunks.
3. **Embedding Generation:** Hugging Face generates vector embeddings for the text.
4. **Vector Storage:** FAISS stores the embeddings for efficient similarity search.
5. **User Query:** The user submits a medical or healthcare-related question.
6. **Retrieval:** FAISS retrieves the most relevant document chunks.
7. **Answer Generation:** Google Gemini uses the retrieved context to generate a structured response.
8. **Display:** The answer and retrieved source documents are displayed in the Streamlit interface.

## 📂 Project Structure

```text
MediQuery-AI/
│
├── app.py
├── create_memory_for_llm.py
├── connet_memory_with_llm.py
├── requirements.txt
├── .env
├── .gitignore
│
└── vectorstore/
    └── db_faiss/
        ├── index.faiss
        └── index.pkl
```

## 💻 Installation and Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd MediQuery-AI
```

**2. Create a virtual environment (optional)**

```bash
python -m venv venv
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
```

**5. Run the application**

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `GOOGLE_API_KEY` | API key required for Google Gemini |

**Important:** Never upload your `.env` file or API keys to GitHub.

## ⚠️ Disclaimer

MediQuery AI is intended for educational and informational purposes only. It does not provide professional medical diagnosis, treatment, or prescriptions. Always consult a qualified healthcare professional for medical concerns.

## 👨‍💻 Author

**Deepu Kumar**

B.Tech – Electronics and Communication Engineering

---

⭐ If you find this project useful, consider giving the repository a star!
