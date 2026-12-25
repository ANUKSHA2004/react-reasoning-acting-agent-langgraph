# ReAct: Reasoning and Acting AI Agents with LangGraph

## Project Overview

This project demonstrates the development of a ReAct (Reasoning + Acting) AI Agent using LangGraph.

The agent combines reasoning capabilities with external tool integration to solve complex problems through iterative thinking, acting, and observing.

Instead of generating answers using only its internal knowledge, the agent can interact with external tools such as search engines, calculators, and APIs to gather information and solve problems.

## Project Objectives

- Understand the ReAct framework.
- Build intelligent AI agents using LangGraph.
- Implement reasoning and action cycles.
- Integrate external tools into AI agents.
- Implement tool calling and observation.
- Develop agents capable of solving multi-step problems.

## Technologies Used

- Python
- LangGraph
- LangChain
- Large Language Models (LLMs)
- Tool Calling
- Search Engines
- Calculator Tools
- Generative AI

## ReAct Framework

ReAct stands for Reasoning + Acting.

It combines three important capabilities:

1. **Reasoning:** The agent determines what information or actions are needed.
2. **Acting:** The agent executes tools to retrieve information or perform tasks.
3. **Observing:** The agent evaluates tool results and uses them to determine the next step.

## Agent Workflow

Think → Act → Observe → Think → Act → Final Answer

## Key Features

- Multi-step reasoning
- External tool integration
- Dynamic tool selection
- Tool execution and observation
- Iterative problem-solving
- Graph-based agent orchestration

## Architecture

The agent follows a cyclic workflow:

1. User submits a complex question.
2. LLM reasons about the problem.
3. Agent selects an appropriate tool.
4. Tool executes the requested action.
5. Agent observes the returned result.
6. Agent continues reasoning or performs another action.
7. Agent produces the final answer.

## Practical Application

The agent solves problems that require both logical reasoning and external information retrieval.

Example tools include:
- Search tools
- Calculator
- External APIs

## Learning Outcomes

- Building ReAct agents using LangGraph.
- Understanding agent reasoning and action cycles.
- Implementing tool-based problem solving.
- Managing state in graph-based workflows.
- Developing advanced Agentic AI applications.

## Acknowledgement

Based on the guided lab: ReAct: Build Reasoning and Acting AI Agents with LangGraph.

## Author

Anuksha Karthik
M.tech Data Science 
