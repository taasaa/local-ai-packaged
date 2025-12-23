# Project Overview

**Local AI Native** is a comprehensive, self-hosted AI development environment designed to bootstrap a local "AI Agent" stack. It integrates low-code workflow automation, a backend-as-a-service database, and a chat interface, all orchestrated via Docker Compose.

The project is a forked and enhanced version of the `n8n-io/self-hosted-ai-starter-kit`, adding services like Flowise, Neo4j, SearXNG, and Caddy to the core n8n + Ollama + Supabase stack.

## Architecture

The system is composed of two main Docker Compose stacks that are orchestrated together:

1.  **Supabase Stack:** Located in `supabase/docker/docker-compose.yml`. This provides the Postgres database, Authentication, Vector Store (`pgvector`), and other backend services.
2.  **Local AI Stack:** Defined in the root `docker-compose.yml`. This includes the application logic and interfaces:
    *   **n8n:** The central workflow automation tool.
    *   **Open WebUI:** A ChatGPT-like interface for interacting with models and agents.
    *   **Flowise:** A drag-and-drop AI agent builder.
    *   **SearXNG:** A metasearch engine for privacy-respecting web searches.
    *   **Neo4j:** Graph database for knowledge graphs.
    *   **Caddy:** Reverse proxy for managing access and TLS.
    *   **Langfuse:** LLM observability platform.

**Ollama Integration (macOS Specifics):**
This project is configured to rely on a **native Ollama instance running on the host machine**.
*   **Why:** Docker containers on macOS cannot directly access the host GPU (Metal). Running Ollama natively allows it to utilize the Mac GPU for efficient inference.
*   **Connection:** Services connect to Ollama via `host.docker.internal:11434`.

## Key Files & Directories

*   **`start_services.py`**: The main entry point. It handles the orchestration logic:
    1.  Clones/Updates the Supabase submodule.
    2.  Starts the Supabase stack.
    3.  Waits for initialization.
    4.  Starts the Local AI stack with the appropriate profile and environment overrides.
*   **`docker-compose.yml`**: Defines the core AI services (n8n, Open WebUI, Flowise, etc.).
*   **`supabase/docker/docker-compose.yml`**: Defines the Supabase infrastructure.
*   **`.env`**: Central configuration file for secrets and port settings.
*   **`n8n/backup/workflows/`**: Contains pre-loaded n8n workflows (e.g., RAG agents).

## Development Conventions

*   **Orchestration:** Always use `python start_services.py` instead of running `docker compose up` directly, as the script handles the multi-stack dependency and initialization order.
*   **Configuration:**
    *   Supabase configuration is mirrored from the root `.env` to `supabase/docker/.env` by the start script.
*   **Profiles:** The start script supports profiles (`--profile cpu`, `--profile gpu-nvidia`), but for macOS users, the focus is on the `cpu` profile for containers while offloading inference to the host Ollama.
*   **Data Persistence:** Data is stored in Docker volumes (e.g., `n8n_storage`, `supabase/docker/volumes/db/data`).
*   **Access:**
    *   n8n: `http://localhost:5678`
    *   Open WebUI: `http://localhost:3000`
    *   Supabase Studio: `http://localhost:8000` (via Kong/Caddy routing)

## Building and Running

1.  **Prerequisites:** Docker, Python 3, Git, and **Ollama installed and running natively**.
2.  **Start Ollama:** Ensure your local Ollama instance is running (`ollama serve`).
3.  **Start Services:**
    Run the orchestration script. For macOS (Apple Silicon), use the CPU profile for the containers, as inference is handled externally.
    ```bash
    python start_services.py --profile cpu
    ```
4.  **Update Containers:**
    The start script does not auto-update images. Use `docker compose pull` manually or follow the upgrade steps in `README.md`.
