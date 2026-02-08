# Need for Evil: AI Debate

A philosophical duel between two artificial intelligences simulating historical figures: **William Shakespeare** and **Niccolò Machiavelli**.

## Overview
This project uses Large Language Models (LLMs) to stage a debate on the topic of **"The Need for Evil"**. 
- **Shakespeare** (powered by Groq's Llama 3) argues that evil is a disrupting force of chaos that must be overcome by order and virtue.
- **Machiavelli** (powered by Ollama's Llama 3.2) argues that "evil" is a necessary tool of statecraft, justified by the stability it brings.

## Technologies Used
- **Python**
- **Jupyter Notebook**
- **Groq API**: For high-speed inference (Simulating Shakespeare).
- **Ollama**: For local model execution (Simulating Machiavelli).
- **OpenAI Client**: Used as a universal interface for both providers.

## Setup

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/uzaybkr/Need-for-Evil-.git
    cd Need-for-Evil-
    ```

2.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Variables**:
    Create a `.env` file in the root directory and add your API keys:
    ```env
    GROQ_API_KEY=your_groq_api_key
    ```
    *(Note: Ollama runs locally and does not require an API key by default)*

4.  **Run the Debate**:
    Open `two_bots_chat.ipynb` in Jupyter Lab or VS Code and run all cells.

## Models
- **Shakespeare**: `llama-3.3-70b-versatile` (via Groq)
- **Machiavelli**: `llama3.2` (via Ollama)
