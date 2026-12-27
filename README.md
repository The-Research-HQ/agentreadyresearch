# Agent Ready Research

Sourced records on agent-ready software from Agent Ready Research: check if an AI agent can operate a product and what a test costs.

The plugin connects Claude to the read-only server at https://agentreadyresearch.com/mcp. The server returns records that the editors of Agent Ready Research collected from public pages of vendors and review sites. Each answer has a source and a check date. Nobody tested the products, and no vendor pays to be listed.

## What is inside

- `agent-ready-check`: Check whether an AI agent can operate a software product: official MCP server with write actions, monthly payment, online signup. Use when someone asks if Claude or another agent can work with a tool, or which tools of a category are ready for agents.
- `cost-estimate`: Estimate a software bill from published list prices. Cost of a test with an AI agent, paid by the month, on 101 products that pass all three agent-ready checks and publish a price. Use when someone asks what one of these would cost.

## What it sends

Claude sends the server the category, the requirements, the product names or the numbers for a cost estimate from your question. The server needs no account, changes nothing and does not store your questions. The plugin runs no code on your computer.

Setup and examples: https://agentreadyresearch.com/tools/mcp-server/
