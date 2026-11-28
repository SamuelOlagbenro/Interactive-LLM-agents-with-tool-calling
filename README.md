# 🤖 Interactive LLM Agents with Tool Calling

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/LLM-Tool_Calling-purple?style=for-the-badge" />
</p>

## 📌 Overview

This project demonstrates how to build interactive Large Language Model (LLM) agents capable of selecting and executing custom tools based on natural language instructions.

Using LangChain and OpenAI models, the project explores how LLMs can go beyond generating text by interacting with external Python functions to perform calculations and solve user requests.

The implementation demonstrates the complete tool-calling workflow, from defining custom tools and binding them to an LLM to executing tool calls and returning context-aware responses.

## 🎯 Project Objectives

* Initialize chat models for tool interactions.
* Create custom Python tools using LangChain’s @tool decorator.
* Bind multiple tools to an LLM.
* Enable LLMs to identify appropriate tools based on user requests.
* Extract tool names, arguments, and call IDs.
* Execute selected tools dynamically.
* Maintain conversation history using LangChain message objects.
* Build reusable agent classes to automate tool execution.

## ⚙️ How It Works

The project implements a structured tool-calling workflow:

1. User Input: The user submits a request in natural language.
2. LLM Processing: The language model interprets the request and determines whether a tool is required.
3. Tool Selection: The model identifies the appropriate tool and generates its arguments.
4. Tool Execution: Python executes the selected function.
5. Response Integration: The tool result is added to the conversation history.
6. Final Response: The LLM processes the tool output and generates a natural-language answer.

## 🛠️ Custom Tools Implemented

The project introduces custom arithmetic tools:

Tool	Functionality
add	Adds two numbers
subtract	Subtracts one number from another
multiply	Multiplies two numbers
calculate_tip	Calculates a tip based on a bill and percentage

## 🧠 Agent Architecture

The project introduces a reusable ToolCallingAgent class that brings the tool-calling workflow together.

The agent is responsible for:

* Binding available tools to the LLM.
* Processing user queries.
* Identifying and extracting tool calls.
* Executing the corresponding Python functions.
* Returning results through the language model.

This approach demonstrates how individual tool integrations can be organized into a reusable agent architecture.

## 💻 Technology Stack

* Python: Core programming language.
* LangChain: LLM orchestration and tool integration.
* LangChain Core: Custom tool definitions and message handling.
* LangChain OpenAI: Integration with OpenAI chat models.
* OpenAI GPT-4o-mini: Language model used for tool-calling demonstrations.
* Jupyter Notebook: Interactive development and experimentation.

## 📦 Installation

Clone the repository:

git clone https://github.com/samueleniola/interactive-llm-agents-tool-calling.git

Navigate into the project directory:

cd interactive-llm-agents-tool-calling

Install the required dependencies:

pip install langchain==0.3.25
pip install langchain-openai==0.3.19

## 🔑 API Configuration

To execute the notebook outside the Skills Network environment, configure your own OpenAI API key.

import os
from langchain.chat_models import init_chat_model
os.environ["OPENAI_API_KEY"] = "your-api-key"
llm = init_chat_model(
    "gpt-4o-mini",
    model_provider="openai"
)

Security: Never commit API keys or other sensitive credentials to GitHub. Use environment variables or a .env file.

## 🚀 Learning Outcomes

Through this implementation, I explored:

* LLM function and tool calling.
* Custom tool development with LangChain.
* Dynamic function execution.
* Tool-call argument extraction.
* Conversation state management.
* LLM-to-tool communication.
* Building reusable AI agent classes.

## 🔮 Future Improvements

Potential extensions to this implementation include:

* Supporting multiple tool calls in a single interaction.
* Adding error handling and input validation.
* Integrating external APIs and real-world services.
* Implementing conversation memory.
* Exploring LangGraph for more advanced agent workflows.
* Building a user-facing interface for interacting with the agent.

👨‍💻 Author

Samuel Olagbenro

Data Scientist | AI/ML Engineer | Generative AI & Agentic AI Enthusiast

* GitHub: @samueleniola
* LinkedIn: Samuel Olagbenro
* Portfolio: Data Science Portfolio

⸻

⭐ If you find this project useful, consider giving the repository a star!
