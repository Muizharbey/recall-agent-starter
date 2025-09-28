# Recall Agent Starter

A minimal TypeScript agent that stores/retrieves memories from Recall Network and uses an LLM (OpenAI) to answer queries with stored context.

## Setup
1. Copy `.env.example` to `.env` and fill in keys: `RECALL_API_KEY`, `OPENAI_API_KEY`.
2. Install deps: `npm install`
3. Run: `npm run start`

## Features
- Saves a sample memory into Recall
- Queries Recall for relevant memories
- Calls OpenAI LLM with retrieved context
- Saves the answer back to Recall

## Notes
- Check `@recallnet/agent-toolkit` docs for latest APIs.
