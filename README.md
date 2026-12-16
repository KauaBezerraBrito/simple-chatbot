# Simple Chatbot

A personal Python project exploring local language models for text generation, summarization, and conversational AI through a Streamlit interface.

## Features

- Text generation from user prompts.
- Automatic text summarization.
- Conversational chat with session-based message history.
- Local model inference using GPU acceleration.

## Technologies

- Python
- Streamlit
- PyTorch
- Hugging Face Transformers
- NVIDIA CUDA

## Models

| Task | Model |
| --- | --- |
| Text Generation | microsoft/Phi-4-mini-instruct |
| Summarization | facebook/bart-large-cnn |
| Chat Completion | microsoft/Phi-4-mini-instruct |

## Project Structure

```text
simple-chatbot/
├── chat_completion.py
├── generation.py
├── main.py
├── summarization.py
├── requirements.txt
└── .gitignore
```

## Development Environment

The project was originally developed on the following configuration:

- OS: Windows
- CPU: Intel Core i7-13645HX
- GPU: NVIDIA GeForce RTX 4050 (6 GB VRAM)
- RAM: 16 GB DDR5

These specifications describe the original development environment, not the minimum system requirements.

## Running the Application

The original implementation requires a CUDA-capable NVIDIA GPU and a compatible PyTorch installation.

The project dependencies are listed in `requirements.txt`.

After configuring the environment and installing the dependencies, start the application with:

```bash
streamlit run main.py
```

## Learning Objectives

- Integrating pre-trained language models.
- Understanding local model inference.
- Working with different Transformers pipelines.
- Managing conversation history with Streamlit session state.
- Organizing Python code into separate modules.

## Limitations

- The current implementation requires CUDA.
- Models are initialized when their modules are imported.
- Text generation and chat initialize separate instances of the same model.