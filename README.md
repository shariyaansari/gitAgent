# CloudOptEnv Agent

CloudOptEnv is a GitAgent-standard DevOps auditor focused on one job: detect resource waste in cloud and WebContainer-style environments before it becomes cost, instability, or OOM failures.

## Why this exists

Teams often copy memory settings from full VMs into constrained runtimes. Example: an 8 GB Node heap setting in a 2 GB environment. The result is unstable builds, hidden performance regressions, and unnecessary spend.

CloudOptEnv is designed to catch these issues early, explain them with hard numbers, and propose safer settings.

## What it does

- Audits common configuration inputs such as package.json and related runtime settings.
- Flags over-provisioned memory and environment mismatches.
- Calculates waste ratios and impact in plain language.
- Produces an optimization report with actionable recommendations.
- Operates with strict safety rules (no destructive actions, no secret leakage behavior, explicit confirmation before file writes).

## Project layout

- agent.yaml: Agent manifest (name, model, runtime, skills).
- soul.md: Agent persona and communication style.
- RULES.md: Hard constraints and safety rules.
- skills/parse-config: Configuration parsing skill.
- skills/check-resource-limits: Resource analysis skill.
- memory/: Persistent memory for the agent.

## Prerequisites

- Node.js 18+
- npm
- Git

## Quick start

This path avoids adapter-specific runtime issues and works across interfaces.

1. Install dependencies:

	npm install

2. Export a portable system prompt:

	npx @open-gitagent/gitagent@0.1.7 export -f system-prompt > agent-prompt.txt

3. Open agent-prompt.txt, copy the content, and paste it as the first message in your LLM interface.

4. Ask for an audit with a sample config payload.

## Example audit prompt

Use this in your chat UI after loading the exported system prompt:

Hello. Audit this config and produce OPTIMIZATION_REPORT.md recommendations.

{
  "scripts": {
	 "start": "NODE_OPTIONS='--max-old-space-size=8192' node index.js",
	 "build": "NODE_OPTIONS='--max-old-space-size=4096' npm run compile"
  }
}

## Running with gitagent CLI

You can also run directly from this folder:

	npx @open-gitagent/gitagent@0.1.7 run --dir . --adapter openai

Important notes:

- The adapter value terminal is not supported in gitagent 0.1.7.
- If you use adapter openai, set OPENAI_API_KEY first.
- If you use adapter claude, install Claude Code CLI and ensure the claude binary is on PATH.

## Troubleshooting

### Error: Unknown adapter terminal

Cause: terminal is not a supported adapter in this gitagent version.

Fix: use one of the supported adapters such as openai, claude, git, or prompt.

### Error: spawnSync claude ENOENT

Cause: Claude CLI is not installed or not on PATH.

Fix:

1. npm install -g @anthropic-ai/claude-code
2. Verify with: where claude

### Error: OPENAI_API_KEY environment variable is not set

Cause: OpenAI adapter selected without API key.

Fix on Windows:

1. setx OPENAI_API_KEY "your_api_key"
2. Open a new terminal session.

## Roadmap

- Auto-generate optimization pull requests.
- Expand dependency-level cost and performance auditing.
- Add richer environment detection for CI and containerized workflows.