1. Why is Python the dominant language for AI, even though it isn't the fastest?
A: Python acts as the orchestrator. The heavy computation is often performed by optimized libraries written in C, C++, or CUDA, while Python provides a clean, productive interface.

2.What happens after you press Send in ChatGPT?
A: 
You
↓
Browser
↓
HTTPS Request
↓
Backend API
↓
Authentication
↓
Model
↓
Response
↓
Browser
↓
You

3.What is an LLM?
A: Large Language Model
L- It has been trained on an enormous amount of text.
L- It processes and generates human language (and code).
M- A mathematical model that predicts what comes next based on patterns it learned during training.

4.Why are tokens important?
A: A token is a unit of text that the model processes and Even punctuation and spaces can influence tokenization

This matters because:

Models have context limits measured in tokens.
API pricing is often based on tokens.
Longer prompts consume more of the context window

5.Why are AI APIs similar to AWS or Kubernetes APIs?
A: AI models are typically exposed through APIs too
Your App
↓
HTTP Request
↓
AI API
↓
Model
↓
HTTP Response
↓
Your App