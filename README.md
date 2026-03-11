# Personal-Research-Assistant

AI Research Assistant using LangGraph

A multi-agent research assistant built with LangGraph and LangChain that autonomously researches a topic, conducts structured analyst interviews, retrieves information from external sources, and generates a comprehensive report.

This project demonstrates how agent orchestration, retrieval, and structured reasoning can be combined to automate the research workflow.

# Overview

The system simulates a team of AI analysts who investigate a topic and produce insights through a structured process:
	1.	Generate analyst personas
	2.	Conduct expert interviews
	3.	Retrieve external knowledge
	4.	Aggregate insights
	5.	Produce a final research report

The project uses LangGraph to orchestrate the workflow as a stateful agent graph.

# System Architecture

Research Workflow:

User Topic
     │
     ▼
Generate Analysts
     │
     ▼
Interview Experts
     │
     ├── Web Search
     └── Knowledge Retrieval
     │
     ▼
Aggregate Insights
     │
     ▼
Generate Final Report


The following diagram shows the LangGraph workflow used in this project.

![LangGraph Workflow](langgraph_workflow.png)

# Key Features

• Multi-agent research workflow

• LangGraph state-based orchestration

• Parallel interview execution

• Retrieval-augmented research

• Human-in-the-loop analyst validation

• Structured research report generation

• Compatible with OpenAI or other LLM providers

# Technology Stack

Component                                       Technology

Agent orchestration                             LangGraph

LLM framework                                   LangChain

State management                                TypedDict / Pydantic

Messaging                                       LangChain message schema

Tracing                                         LangSmith

Language                                        Python

# Installation

``` git clone https://github.com/yourusername/research-assistant.git
cd research-assistant ```

Install dependencies

``` %pip install --quiet -U langgraph langchain_openai langchain_community langchain_core tavily-python wikipedia ```

