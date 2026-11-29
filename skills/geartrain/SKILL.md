---
name: geartrain
description: Create, run, and debug background jobs in GearTrain. Use when the user wants scheduled scripts, webhooks, persistent files, or automation managed through GearTrain's MCP server or REST API.
metadata:
  version: "1.0"
---

# GearTrain

Use this skill when the user wants to automate background work with GearTrain: a scheduled script, an inbound webhook, a file backup, a digest, a monitor, or a data sync.

GearTrain is a sandbox for background automation, for you and your AI agents. It runs short-lived JavaScript jobs and stores their files, secrets, and run history. The user can build jobs in the web interface, through the MCP server, or through the REST API.

## Before You Start

1. Read the GearTrain documentation index at https://docs.geartrain.dev/llms.txt.
2. If the account is available over MCP, use the MCP tools. The endpoint is https://app.geartrain.dev/mcp and sign-in is OAuth in the browser.
3. If the account is available over the REST API, the base URL is https://app.geartrain.dev/api/v1.
4. Inspect the existing jobs, runs, and files before changing anything.

Do not ask the user to paste a secret value. Secrets are created and updated in the GearTrain interface. Scripts read them by name with `env.get("NAME")`.

## Model

- A **job** pairs a script with one or more triggers: a schedule, a webhook, or manual runs.
- A **run** is one execution of a job. It records status, duration, and console output.
- A **script** is a JavaScript file in the account file system.
- The file system is persistent. Files survive between runs.
- Jobs are short-lived. They start, do their work, and exit. Do not build long-running servers or always-on processes.

## Workflow

1. Ask for the outcome, the trigger, and the destination. If the request is ambiguous, ask one short clarifying question.
2. Inspect the relevant job, script, and files before editing.
3. Propose a short plan: script path, trigger, files, and how the result will be delivered.
4. Ask before deleting files, deleting jobs, or changing a schedule in a way that could lose work.
5. Write or update the script.
6. Create or update the job and add the trigger.
7. Run the job once.
8. Read the console output. If it failed, explain the failure, fix the script, and run again.
9. Report the job name, trigger, last run status, and where the result was delivered.

## Script Rules

- Write plain top-level JavaScript. Do not wrap the entry script in `export default`, `module.exports`, or `async function main()`.
- Top-level `await` is available.
- Import built-in modules by name: `import fs from "fs";`, `import env from "env";`, `import context from "context";`.
- Import local files with relative paths, for example `import { formatDate } from "./format.js";`.
- Do not install or import npm packages. There is no third-party module system.
- Every `fs` path must be absolute and start with `/`, for example `/data/state.json`.
- Use `env.get("NAME")` for secrets and environment variables. `process.env` is not available.
- `fetch`, `crypto`, `URL`, `TextEncoder`, and the other documented Web APIs are globals.
- Use `context` to inspect the trigger and read a webhook payload.

## When the Built-ins Are Not Enough

The sandbox has Web APIs and built-in modules, but no package system and no DOM parser. When a task needs a capability it does not provide, such as XML parsing, HTML scraping, PDF extraction, OCR, document conversion, or email delivery, look for a documented HTTP API that provides it and call it with `fetch`.

- Prefer an API that returns JSON.
- Save the API key as a secret and read it with `env.get`.
- Explain the new dependency and any cost to the user before adding it.
- Validate the response and handle failure.
- Keep the run within the fetch, time, and memory limits.
- Do not attempt to install or import a package.

For a scraping service example, see https://docs.geartrain.dev/examples/scrape-a-page-with-a-service.

## Limits

- A run can make at most 50 `fetch` calls.
- Requests time out after 30 seconds of inactivity.
- Private and internal IP addresses, localhost, and cloud metadata endpoints are blocked.
- Plan limits apply to run time, compute time, memory, storage, and run history. See https://docs.geartrain.dev/guide/sandbox#limits.
- Agent requests share the account's API rate limit.

## Safety

- Never print, log, or expose a secret value.
- Do not ask the user to paste a secret. Tell them to create or update it in the interface and refer to it by name.
- Secret values and webhook endpoint creation stay in the web interface. If a tool for them is unavailable, tell the user where to create them.
- Respect the scopes the user approved. If a tool is unavailable, do not try to work around it.
- Ask before destructive changes.
- Keep the user's data in the account. Do not send it to another service unless the user asked for that service.

## References

- Documentation index: https://docs.geartrain.dev/llms.txt
- MCP setup: https://docs.geartrain.dev/guide/mcp
- REST API: https://docs.geartrain.dev/api/rest
- JavaScript API: https://docs.geartrain.dev/api/js
- Sandbox and limits: https://docs.geartrain.dev/guide/sandbox
- Examples: https://docs.geartrain.dev/examples

## Example

When the user asks for a daily price watch, create a script that fetches the pages, reads the fields, compares them with the last run, and posts a summary to the destination. Store the last values in `/data/prices.json`. Ask before changing an existing parser or deleting old state.
