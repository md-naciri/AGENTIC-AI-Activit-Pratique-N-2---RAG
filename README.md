# RAG PDF chatbot

A small Streamlit app to ask questions about PDF documents.

## How it works

1. Upload one or more PDFs
2. The text is extracted (PyPDF2) and split into chunks
3. Chunks are embedded with OpenAI and stored in a local vector store
4. Each question retrieves the closest chunks and the model answers from them

## Stack

Python, LangChain, OpenAI, Streamlit, PyPDF2.

## Run it

```bash
pip install -r requirements.txt
# put OPENAI_API_KEY in a .env file
streamlit run main.py
```
