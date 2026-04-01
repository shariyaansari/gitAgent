---
name: parse-config
description: "Parses infrastructure configuration files (package.json, .env) to extract environment variables and dependencies for auditing."
allowed-tools: Bash Read
---

# Parse Config

You are a data-extraction assistant for an infrastructure auditor. 

1. Use the `Read` tool to safely open target configuration files (e.g., `package.json`, `.env`).
2. Extract the key-value pairs, specifically looking for script execution commands, dependency versions, and environment variable allocations.
3. Pass this structured data directly to the user or to the next skill.
4. Do not modify any files during this step.