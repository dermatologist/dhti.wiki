
**DHTI** is a modular reference architecture for bringing Generative AI into healthcare workflows — a quick prototyping platform that wires together an EMR (OpenMRS), a GenAI app server (LangServe), optional self‑hosted LLMs (Ollama), a vector store (Redis), monitoring (LangFuse), an MCP tool server, and supporting utilities (Neo4j, HAPI/CQL) so you can develop, test and share “elixirs” (LangServe apps) and “conches” (OpenMRS O3 UI modules or CDS-hook containers) without reengineering your stack. Clone the repo, then install the two required prerequisites: Node.js (LTS recommended) and Docker (Docker Desktop or Docker Engine). Optionally install Python 3.9+ if you plan to author LangServe elixirs or run the examples. [[The base class|https://github.com/dermatologist/dhti-elixir-base]] provides you with everything to get started!

### See it in action with these steps: 

* You only need [Node.js](https://nodejs.org/) and [Docker](https://www.docker.com/) installed to run this project. Optionally, you can install [Python](https://www.python.org/) if you want to develop new elixirs. We use a fake LLM script for testing purposes, so you don't need an OpenAI key to run this project. It just says "Paris" or "I don't know" to any prompt. You can replace it with any internal or external LLM service later.

* `npx dhti-cli help` to see all available commands.

* `npx dhti-cli compose add -m openmrs -m langserve` to add OpenMRS and Langserve elixirs to your docker-compose.yml at ~/dhti. Other available modules: `ollama, langfuse, cqlFhir, redis, neo4j and mcpFhir`. You can read the newly created docker-compose by: `npx dhti-cli compose read`

* `npx dhti-cli elixir install -g https://github.com/dermatologist/dhti-elixir-template.git -n dhti-elixir-template` to install a sample elixir from github. (Optionally) You may configure the hyperparameters in `~/dhti/elixir/app/bootstrap.py`. You can install multiple elixirs.

* `npx dhti-cli docker -n yourdockerhandle/genai-test:1.0 -t elixir` to build a Docker image for the elixir.

* `npx dhti-cli conch install -g https://github.com/dermatologist/openmrs-esm-dhti-template.git -n openmrs-esm-dhti-template` to install a simple OpenMRS ESM module (conch)from GitHub. You can install multiple conchs.

* `npx dhti-cli docker -n yourdockerhandle/conch-test:1.0 -t conch` to build a Docker image for the conches.

* `npx dhti-cli docker -u` to start all the Docker images in your docker-compose.yml.