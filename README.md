# 🍕 Mr. Pizza - Local AI Agent

A local AI-powered chatbot that answers questions about a pizza restaurant using LangChain, Ollama, and vector embeddings. This project runs entirely on your local machine without any cloud dependencies.

---

## 📋 Prerequisites

Before setting up this project, you'll need to install and configure Ollama with the required models.

### 1. Setup Ollama

**What is Ollama?**  
Ollama is a tool that lets you run large language models locally on your computer. No internet or cloud services required!

**Installation Steps:**

1. Download Ollama from [ollama.ai](https://ollama.ai)
2. Install it on your system (macOS, Linux, or Windows)
3. Start the Ollama service by opening the Ollama application

### 2. Download the Embedding Model (mxbai-embed-large)

**What is an Embedding Model?**  
An embedding model converts text into numerical vectors (lists of numbers). These vectors capture the meaning of the text in a way that computers can understand. For example, "delicious pizza" and "tasty pizza" would have similar vectors because they mean similar things. This allows us to find similar reviews in our database based on user questions.

**Download the Model:**

```bash
ollama pull mxbai-embed-large
```

This command downloads the embedding model (~660MB). It will take a few minutes depending on your internet speed.

### 3. Download the Chat Model (llama3.2)

This is the main language model that will answer questions about the restaurant.

**Download the Model:**

```bash
ollama pull llama3.2
```

This command downloads the Llama 3.2 model (~5GB). It will take several minutes to complete.

**Verify the models are downloaded:**

```bash
ollama list
```

You should see both `mxbai-embed-large` and `llama3.2` in the list.

---

## 🚀 Project Setup

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd python-local-ai-agent
```

### 2. Create a Virtual Environment

A virtual environment is an isolated Python workspace for this project. It keeps your project dependencies separate from other projects.

**Create the virtual environment:**

```bash
python3 -m venv venv
```

**Activate the virtual environment:**

```bash
# On macOS/Linux
source venv/bin/activate

# On Windows
venv\Scripts\activate
```

When activated, your terminal prompt will show `(venv)` at the beginning.

### 3. Install Required Libraries

With the virtual environment activated, install all project dependencies:

```bash
pip install -r requirements.txt
```

**What's being installed:**

- `langchain` - Framework for building AI applications
- `langchain-ollama` - Integration between LangChain and Ollama
- `langchain-chroma` - Vector database integration
- `pandas` - Data processing library

---

## 📁 Project Structure & File Explanations

### `vector.py` - Vector Database Setup

**What it does:**

This file sets up a vector database that stores restaurant reviews as embeddings. Think of it like creating a searchable library of reviews.

**How it works step-by-step:**

1. **Loads the CSV data** - Reads the restaurant reviews from `realistic_restaurant_reviews.csv`
2. **Creates embeddings** - Converts each review text into numerical vectors using the `mxbai-embed-large` model
3. **Stores in Chroma** - Saves these vectors in a local vector database (Chroma) for fast searching
4. **Creates a retriever** - Sets up a search tool that can find the 5 most similar reviews to any question

**When you run it:**

- First time: Creates the vector database and loads all reviews (~5-10 seconds)
- Subsequent times: Uses the existing database (very fast)

### `main.py` - Chat Interface

**What it does:**

This is the main chatbot application. It:

1. Asks you questions about the pizza restaurant
2. Searches through past reviews to find relevant ones
3. Uses the AI model (llama3.2) to answer your question based on those reviews
4. Displays the answer

**How it works:**

1. **Takes your question** - Prompts you to ask about the restaurant
2. **Searches reviews** - Uses the vector database to find 5 most relevant reviews
3. **Generates answer** - Sends the question + relevant reviews to the AI model
4. **Shows result** - Displays the AI's answer

---

## ▶️ Running the Application

### Step 1: Make Sure Ollama is Running

Before running the chatbot, make sure Ollama is running in the background. You should have the Ollama application open.

### Step 2: Activate Virtual Environment

```bash
# On macOS/Linux
source venv/bin/activate

# On Windows
venv\Scripts\activate
```

### Step 3: Run the Chatbot

```bash
python main.py
```

### Step 4: Ask Questions

Once the application starts, you'll see:

```
-----------------Mr.Pizza-----------------

Ask your question (q to quit):
```

**Example questions:**

- "What do customers think about the pizza quality?"
- "Are the prices good?"
- "How is the service?"
- "Is the food fresh?"
- "What are the common complaints?"

Type `q` and press Enter to exit the chatbot.

---

## 🔧 Troubleshooting

**Error: "Connection refused"**

- Make sure Ollama is running. Open the Ollama application or run `ollama serve`

**Error: "Model not found"**

- Make sure you've downloaded both models: `ollama pull mxbai-embed-large` and `ollama pull llama3.2`

**Error: "No module named 'langchain'"**

- Make sure you've activated the virtual environment and run `pip install -r requirements.txt`

**Slow first run:**

- The first time `vector.py` runs, it needs to load all reviews and create embeddings. This can take a few minutes.

---

## 📊 Dataset

The project uses `realistic_restaurant_reviews.csv` which contains real-like customer reviews with:

- Review titles
- Full review text
- Star ratings
- Review dates

---

## 🎯 How It All Works Together

```
Your Question
    ↓
Vector Database (finds similar reviews)
    ↓
Relevant Reviews + Your Question
    ↓
AI Model (llama3.2) processes and answers
    ↓
Answer about the Pizza Restaurant
```

---

## 📝 Notes

- All data and models run locally on your machine - no cloud services needed
- The first run will take longer as it processes reviews and downloads model weights
- The vector database is persistent, so subsequent runs are much faster

Enjoy asking questions about your pizza restaurant! 🍕
