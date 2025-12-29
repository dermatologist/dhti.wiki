
**DHTI** is a modular reference architecture for bringing Generative AI into healthcare workflows — a quick prototyping platform that wires together an EMR (OpenMRS), a GenAI app server (LangServe), optional self‑hosted LLMs (Ollama), a vector store (Redis), monitoring (LangFuse), an MCP tool server, and supporting utilities (Neo4j, HAPI/CQL) so you can develop, test and share “elixirs” (LangServe apps) and “conches” (OpenMRS O3 UI modules or CDS-hook containers) without reengineering your stack. Clone the repo, then install the two required prerequisites: Node.js (LTS recommended) and Docker. Optionally install Python 3.9+ if you plan to author LangServe elixirs or run the examples. [[The base class|https://github.com/dermatologist/dhti-elixir-base]] provides you with everything to get started!

## Prerequisites
| Required | Optional |
|----------|----------|
| Node.js (LTS) | Python 3.9+ for custom elixirs |
| Docker Engine / Desktop | `uv`, cookiecutter for scaffolding |

No API keys needed for the demo (uses a mock LLM).

### Watch this video

[![DHTI](https://img.youtube.com/vi/5jFFe3wqKM0/0.jpg)](https://www.youtube.com/watch?v=5jFFe3wqKM0)

## Ultra-quick start (1 minute)

```
git clone https://github.com/dermatologist/dhti.git
cd dhti
./demo.sh
```

## Quickstart (10 Minutes)
```bash
# 1. Inspect CLI commands
npx dhti-cli help

# 2. Compose base stack (OpenMRS + LangServe)
npx dhti-cli compose add -m openmrs -m langserve

# 3. (Optional) Add more modules
npx dhti-cli compose add -m redis -m ollama -m neo4j -m langfuse -m cqlFhir -m mcpFhir

# 4. Install sample elixir & conch templates
npx dhti-cli elixir install -g https://github.com/dermatologist/dhti-elixir-template.git -n dhti-elixir-template
npx dhti-cli conch install -g https://github.com/dermatologist/openmrs-esm-dhti-template.git -n openmrs-esm-dhti-template

# 5. Start services
npx dhti-cli docker -u
```

Visit `http://localhost/openmrs/spa/home` (admin / Admin123) to see the conch.

## Add Real LLMs Later
Replace the mock LLM by editing `~/dhti/elixir/app/bootstrap.py` (model name, provider, temperature, etc.). Ollama models can be pulled into the Ollama container and referenced here.

## Iterate Quickly
See [[Hot Reload]] for copying source/dist into running containers for rapid feedback.

## Package & Share
Build images when ready to share:
```bash
npx dhti-cli docker -n yourhandle/genai-test:1.0 -t elixir
npx dhti-cli docker -n yourhandle/conch-test:1.0 -t conch
```

Push to a registry (e.g., Docker Hub) and document usage in your README.

## Clean Up
Stop and remove all containers:
```bash
npx dhti-cli docker -d
```

## Next Steps
- Explore [[Architecture]] for system internals.
- Build new elixirs: [[Scaffolding an Elixir]].
- Browse community modules: [[List of open-source elixirs]] and [[List of open-source conchs]].
- Try advanced features: [[DOCKTOR]], [[Medplum]], [[Synthetic Data]], and [[MCP Agent]].

### See it in action with these steps:

* You only need [Node.js](https://nodejs.org/) and [Docker](https://www.docker.com/) installed to run this project. Optionally, you can install [Python](https://www.python.org/) if you want to develop new elixirs. We use a fake LLM script for testing purposes, so you don't need an OpenAI key to run this project. It just says "Paris" or "I don't know" to any prompt. You can replace it with any internal or external LLM service later.

### Reference Command List
- `npx dhti-cli help` — List all commands.
- `npx dhti-cli compose add -m <modules>` — Add modules to compose.
- `npx dhti-cli compose read` — Show compose file.
- `npx dhti-cli elixir install -g <repo> -n <name>` — Install elixir.
- `npx dhti-cli conch install -g <repo> -n <name>` — Install conch.
- `npx dhti-cli elixir dev ...` / `conch dev ...` — Hot reload workflow.
- `npx dhti-cli docker -u` — Start stack.
- `npx dhti-cli docker -d` — Tear down.
- `npx dhti-cli docker -n <image> -t elixir|conch` — Build image.
- `npx dhti-cli docker bootstrap -f <file> -c <container>` — Update runtime config.