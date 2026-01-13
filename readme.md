# 📚 RAG Document Intelligence System

A production-ready **Retrieval-Augmented Generation (RAG)** application built with **Streamlit**, **LangChain**, and **OpenAI**. This system allows users to upload multiple PDF documents and ask questions about their content in natural language, receiving accurate, context-aware answers.

## 🚀 Features

- **Multi-Document Support**: Upload and process multiple PDF files simultaneously.
- **Intelligent Chunking**: Splits large documents into manageable chunks for efficient retrieval.
- **Vector Search**: Uses **ChromaDB** for fast and persistent similarity search.
- **OpenAI Integration**: Leverages **GPT-3.5 Turbo** (or GPT-4) for high-quality question answering and **OpenAI Embeddings** for semantic understanding.
- **Conversational Memory**: Remembers context from previous questions in the session.
- **Interactive UI**: Clean and responsive interface built with Streamlit.

## 🛠️ Tech Stack

- **Frontend**: Streamlit
- **Framework**: LangChain
- **LLM**: OpenAI GPT-3.5 Turbo
- **Embeddings**: OpenAI Embeddings
- **Vector Database**: ChromaDB
- **PDF Processing**: PyPDF2
- **Environment Management**: Python-dotenv

## ⚙️ Prerequisites

- Python 3.8+
- OpenAI API Key

## 📦 Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/rag-document-intelligence.git
    cd rag-document-intelligence
    ```

2.  **Create a virtual environment (optional but recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables:**
    Create a `.env` file in the root directory:
    ```bash
    touch .env
    ```
    Add your OpenAI API Key:
    ```env
    OPENAI_API_KEY=sk-your-openai-api-key-here
    ```

## 🚀 Usage

1.  **Run the application:**
    ```bash
    streamlit run app.py
    ```

2.  **Access the web interface:**
    Open your browser and navigate to `http://localhost:8501`.

3.  **Chat with your documents:**
    - Use the sidebar to **Upload** your PDF files.
    - Click **Process** to index the documents.
    - Type your question in the text input box and receive answers!

## 📂 Project Structure

```
├── app.py                 # Main application file
├── htmlTemplates.py       # HTML/CSS templates for the chat interface
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (contains keys, not committed)
└── chroma_db/             # Local vector database storage (not committed)
```

## 📜 License

This project is licensed under the MIT License.