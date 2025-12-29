# MCP Agents

The "Smart" in DHTI comes from **MCP Agents**. These are advanced AI assistants that don't just chat—they can *do* things.

## What is an MCP Agent?
Most chatbots just generate text. An MCP (Model Context Protocol) Agent can "see" tools that you've connected to it and choose to use them to answer a question.

### Example Scenario
**User**: "Is this patient at risk for diabetes?"
**Standard LLM**: "I cannot know that without data."
**MCP Agent**:
1. Checks available tools.
2. Sees a "GetPatientData" tool and a "RiskCalculator" tool.
3. *Action*: Calls `GetPatientData` for the current patient.
4. *Action*: Feeds that data into `RiskCalculator`.
5. **Response**: "Based on the risk score of 8.5 calculated from their recent labs, yes, they are at high risk."

## Using Agents in DHTI
The default `dhti-elixir-template` now includes an MCP-aware agent. When you use the CLI to install it, you get this capability out of the box.

```bash
# Install the agent-enabled elixir
npx dhti-cli elixir install -g https://github.com/dermatologist/dhti-elixir-template.git -n my-agent -b feature/agent2
```

By combining **MCP Agents** with **DOCKTOR** tools, you can build incredibly capable clinical assistants that can read records, look up guidelines, run calculations, and provide evidence-based answers.
