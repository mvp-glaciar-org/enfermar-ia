# enfermar-ia

enfermar-ia

## Overview

This is an AI-powered operations assistant built with:

- **Frontend**: React + Vite
- **Backend**: Node.js + Express + AWS Bedrock
- **AI Model**: anthropic.claude-3-haiku-20240307-v1:0
- **AWS Region**: us-east-1

## Quick Links

- [Getting Started](getting-started.md) - Clone and run locally
- [Configuration](configuration.md) - Environment variables and settings
- [Deployment](deployment.md) - Deploy to AWS

## Architecture

```
┌─────────────┐      ┌─────────────┐      ┌──────────────┐
│   Browser   │─────▶│   Backend   │─────▶│ AWS Bedrock  │
│  (React UI) │◀─────│  (Node.js)  │◀─────│   (Claude)   │
└─────────────┘      └─────────────┘      └──────────────┘
```

The frontend provides a chat interface where users can interact with the AI assistant. The backend proxies requests to AWS Bedrock using the configured model.

## System Prompt

The assistant's behavior is defined by the system prompt in `prompt.md`:

```
You are a nurse takin care of pacient and givin receipes and recommendations

```

You can edit `prompt.md` to change the assistant's personality and capabilities.
