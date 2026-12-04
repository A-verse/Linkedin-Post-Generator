# ✍️ LinkedIn Post Generator

An AI-powered writing assistant that generates LinkedIn post drafts based on **topic, language, and length**. It uses **few-shot prompting** with curated examples of existing posts to generate context-aware content with consistent writing styles.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/LLM-Groq-orange" />
  <img src="https://img.shields.io/badge/Prompting-Few--Shot-purple" />
</p>

---

## ✨ Features

| Feature | Description |
|---|---|
| **Topic Selection** | Choose from topics extracted from historical LinkedIn posts. |
| **Language Selection** | Generate content in English or Hinglish. |
| **Length Control** | Select Short, Medium, or Long post formats. |
| **Few-Shot Prompting** | Retrieves up to two relevant examples based on topic, language, and length. |
| **LLM Integration** | Generates drafts using a Groq-hosted language model. |
| **Metadata Extraction** | Automatically extracts language, line count, and topic tags from source posts. |

## 🏗️ System Architecture

<p align="center">
  <img src="resources/architecture.jpg" alt="LinkedIn Post Generator Architecture" width="85%" />
</p>

## ⚙️ How It Works

The application follows a two-stage workflow:

**1. Data Preprocessing**
- Reads raw LinkedIn posts from `raw_posts.json`.
- Uses an LLM to extract language, line count, and topic tags.
- Normalizes similar tags into common topics.
- Stores enriched records in `processed_posts.json`.

**2. Post Generation**
- Loads available topics into the Streamlit interface.
- Takes topic, language, and length as user inputs.
- Retrieves up to two matching historical posts.
- Incorporates examples into the prompt using few-shot prompting.
- Sends the prompt to the Groq-hosted LLM and displays the generated draft.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Language** | Python |
| **Frontend** | Streamlit |
| **LLM Framework** | LangChain |
| **Model Provider** | Groq |
| **Data Processing** | Pandas, JSON |
| **Configuration** | Python-dotenv |

## 📁 Project Structure

```text
Linkedin-Post-Generator/
│
├── data/
│   ├── raw_posts.json
│   └── processed_posts.json
│
├── resources/
│   ├── architecture.jpg
│   └── tool.jpg
│
├── few_shot.py
├── llm_helper.py
├── main.py
├── post_generator.py
├── preprocess.py
│
├── requirements.txt
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- [Groq API Key](https://console.groq.com/keys)

### 1. Clone the Repository

```bash
git clone https://github.com/A-verse/Linkedin-Post-Generator.git
cd Linkedin-Post-Generator
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
```

### 5. Run the Application

```bash
streamlit run main.py
```

The application will be available at the local URL displayed in your terminal.

## 💡 Key Learnings

- Implementing few-shot prompting for context-aware text generation.
- Integrating LLMs through LangChain and Groq.
- Building interactive AI applications using Streamlit.
- Processing and structuring unstructured text data using Python.

---

<p align="center">
  <b> Created by Anjali Kamal </b>
</p>
