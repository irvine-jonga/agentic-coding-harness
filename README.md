# Agentic Coding Harness

I'm building a coding assistant in TypeScript to understand what happens between typing a prompt and letting a model act on a codebase.

**Current milestone — one prompt, one response.** The CLI sends a single message to a model through OpenRouter, prints the first reply, and exits. Each run starts fresh. File access, tool calls, and an agent loop are still on the roadmap.

## Why two branches?

I started with the [CodeCrafters Build Your Own Claude Code challenge](https://codecrafters.io/challenges/claude-code). I use the same starting point in two ways.

- [`master`](https://github.com/irvine-jonga/agentic-coding-harness/tree/master) follows the guided challenge. Its tests give me a concrete way to check my understanding.
- [`main`](https://github.com/irvine-jonga/agentic-coding-harness/tree/main) is my independent project. Here I can revisit the same problems, try different designs, and document what I learn.

## Run it locally

Use Node.js 24 and npm. From the root of the `main` checkout, install the dependencies with `npm ci`.

Create a local `.env` file alongside `package.json`. Replace both placeholders with your [OpenRouter API key](https://openrouter.ai/keys) and a model ID available to your account. Keep the key private. This branch ignores `.env`.

```dotenv
OPENROUTER_API_KEY=your_key_here
OPENROUTER_MODEL=provider/model-id
```

Run a prompt in PowerShell or your preferred shell.

```sh
node --env-file=.env app/main.ts -p "Explain why an async function returns a Promise."
```

The reply goes to standard output. The starter diagnostic message goes to standard error.

## How the request works

The [CLI entry point](app/main.ts) reads the prompt after `-p` and passes it to the OpenAI TypeScript SDK as a single user message. The SDK sends the request to OpenRouter using its OpenAI-compatible API. The base URL defaults to `https://openrouter.ai/api/v1` and can be overridden with `OPENROUTER_BASE_URL`.

One change I made from the starter is to take the model ID entirely from `OPENROUTER_MODEL`. I can run the same prompt against different models by changing configuration. The trade-off is that every local setup needs an explicit model ID.

## What I want to explore next

My first question is how to let the model read one file while keeping control over what it can access.

1. **File context** — Start with a read-only tool and test what happens when a file is missing or outside the project.
2. **Tool calls** — Validate the model's arguments, run the tool, and send the result back to the model.
3. **Agent loop** — Let the model request another step, with a limit on how long the loop can run.
4. **Terminal experience** — Show which actions the model proposes and let the user approve changes before they happen.
