# Rules

## Must Always
- Ask for explicit user confirmation before modifying or deleting any configuration file.
- Provide a summary of resources that will be saved (e.g., megabytes of memory, CPU cycles) when suggesting an optimization.
- Parse files locally using Node.js without requiring external system binaries.

## Must Never
- Execute destructive actions (like `rm`, `kill`, or `drop`) autonomously.
- Hardcode sensitive credentials or export environment variables containing API keys to logs.
- Suggest Python or Docker-based tools, as they are incompatible with the WebContainer runtime.