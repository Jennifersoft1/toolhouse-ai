<h1 align="center">Toolhouse AI - LLM Agent Platform on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2ea44f?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Toolhouse AI, LLM agents, tool calling, workflow automation, Windows desktop</i></p>

<p align="center"><img src="./assets/cover.png" alt="Toolhouse AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 One-Click Setup</h2>

<p align="center">
  <a href="https://jennifersoft1.github.io/toolhouse-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A platform engineer at a mid-sized logistics company, using Toolhouse AI for about fourteen months to run internal ops agents: ticket triage, document extraction, and nightly report jobs that call a handful of company APIs.

## Opening question

> Q: What does a normal day with Toolhouse AI actually look like for you?

Most mornings start in the Runs view, checking what the overnight agents did and where they stopped. Then it is usually one or two fixes in the tool definitions, a quick test run, and back to other work. The agent builder does most of the heavy lifting; I mostly babysit tool schemas.

## On the workflow

> Q: How do you start a new project in Toolhouse AI?
​
> A: I open the Agent Builder, pick a blank agent, and wire up the tools first, before writing any instructions. The tool registry lets me import an OpenAPI spec or hand-define a function in a few lines. Getting the tools right up front saves rework later, because the prompt mostly writes itself once the tools are clear.
​
> Q: What does the middle of a working session look like?

> A: Lots of Test Console time. I run the agent against saved sample inputs, watch each tool call in the trace panel, and tweak parameters when a call misfires. The step-through trace is the part I use most; it shows exactly which arguments the model passed and what came back.

> Q: How do you finish and deliver an agent?

> A: I flip the agent to a scheduled or webhook trigger, set the retry policy and output schema in the deployment panel, and publish to the workspace. After that it is just watching the Runs dashboard. If a downstream system changes, I version the agent instead of editing live.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Prompt length | overrated once tools are solid |
| Tool schemas | worth polishing early |
| Retries | best kept at defaults |
| Tracing | the real debugging tool |
| Multi-agent chains | overrated for most ops work |

## Closing question

> Q: What would you tell someone starting with Toolhouse AI today?

> A: Turn on the trace panel from day one and read every tool call on your first few test runs. It teaches you more about how the model reasons than any documentation. Also pin your tool schemas in version control early; silent schema drift is the number one thing that breaks agents.

## Notes

Toolhouse AI is a product of its respective vendor; Windows is a trademark of Microsoft Corporation. Feature names and interface details referenced here reflect the author's own usage and may change between releases.

<!-- m:b3aede2ba3 -->
