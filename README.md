# 📚 SmartMindDocs (Multi-PDFs) ChatApp AI Agent 🤖  

Chat seamlessly with *Multiple PDFs* using *LangChain, Google Gemini Pro & FAISS Vector DB* with a sleek *Streamlit UI*. 🚀  
Get *instant, accurate responses* powered by *Google Gemini & Open-Source LLMs*. Transform your PDF experience now! 🔥✨  

---

## 📝 Description  
The *Multi-PDFs Chat Agent* is a *Streamlit-based web app* that allows interactive conversations with your documents.  

Upload multiple PDFs, extract their text, and train an AI chatbot to answer your queries in real-time. Perfect for *students, researchers, professionals, and knowledge workers*.  

📢 *Demo App with Streamlit Cloud (Preview Only)*  

---

## 🎥 Demo  
![Demo Screenshot](https://github.com/user-attachments/assets/ae22dbda-2207-4691-8e03-ef42f18318b8)  

---

## ⚙ How It Works  
<img width="100%" src="https://github.com/user-attachments/assets/cb916102-04f8-4f91-ae7b-5582a3a7a5e7" />  

1. *PDF Loading* → Reads multiple PDF files and extracts text.  
2. *Text Chunking* → Splits extracted text into smaller, manageable chunks.  
3. *Language Model* → Creates embeddings (vector representations) of chunks.  
4. *Similarity Matching* → Finds the most relevant chunks for your question.  
5. *Response Generation* → AI generates context-aware answers from PDFs.  

---

## 🎯 Key Features  

- 📖 *Adaptive Chunking* – Sliding Window for fine-grained & coarse-grained retrieval.  
- 🤖 *Multi-Document QA* – Ask questions across multiple PDFs at once.  
- 📂 *File Compatibility* – Supports both *PDF* & *TXT* formats.  
- 🔗 *LLM Compatibility* – Works with *Google Gemini Pro, OpenAI GPT, Claude, Llama2* & others.  
- ⚡ *Fast Retrieval* – Powered by *FAISS Vector Database*.  

---

## 🌟 Requirements  

- **[Streamlit](https://streamlit.io/)** – Interactive web apps in Python.  
- *google-generativeai* – Google Gemini integration.  
- *python-dotenv* – Manage API keys & environment variables.  
- *LangChain* – Conversational retrieval, embeddings & memory.  
- *PyPDF2* – PDF text extraction.  
- *faiss-cpu* – Efficient similarity search & vector indexing.  
- *langchain_google_genai* – LangChain integration with Google’s Generative AI.  

---

## ▶ Installation  

Clone the repo & install dependencies:  

Install the required Python packages:

pip install -r requirements.txt

Set up your Google API key from https://makersuite.google.com/app/apikey by creating a .env file in the root directory of the project with the following contents:

GOOGLE_API_KEY =<your-api-key-here>

Run the Streamlit app:

streamlit run app.py

## 🌟 Requirements  

- **[Streamlit](https://streamlit.io/)** – A Python library for building interactive web applications.  
- **[google-generativeai](https://pypi.org/project/google-generativeai/)** – Provides Google Gemini generative AI capabilities for chatbots, summarization, dialogue systems, and more.  
- **[python-dotenv](https://pypi.org/project/python-dotenv/)** – Loads environment variables (API keys, configs) from a .env file.  
- **[LangChain](https://python.langchain.com/)** – For conversational retrieval, embeddings, text splitting, vector stores, and chat models.  
- **[PyPDF2](https://pypi.org/project/PyPDF2/)** – A Python library to read, split, merge, and manipulate PDF files.  
- **[faiss-cpu](https://pypi.org/project/faiss-cpu/)** – Facebook AI Similarity Search for efficient vector indexing and similarity search.  
- **[langchain_google_genai](https://pypi.org/project/langchain-google-genai/)** – Integration between LangChain and Google Generative AI SDK for embeddings and responses.  

<img width="100%" src="https://github.com/user-attachments/assets/14c46dd1-2110-4374-ac9f-8bb708295ffa" />  


## 💡 Usage  

To use the *Multi-PDFs 📚 ChatApp AI Agent 🤖*, you can:  

- 👉 Get a *preview on Streamlit Cloud* (Launch App link).  
- 👉 Or run it on your *local system* by following the steps below.  

---

### 🔹 Run Locally  

1. Ensure that you have installed the required dependencies (from requirements.txt).  
2. Add your *Google API Key* to a .env file (MUST). Example:  

   env
   GOOGLE_API_KEY=your-api-key-here


