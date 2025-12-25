# Minimal Devcontainer Template

A minimal Unix-like development container template with Python, OpenJDK (JRE), and Node.js LTS installed.

**Purpose**: provide a small starting point for projects that need Python, Java runtime, and Node tooling inside a reproducible devcontainer.

**Files of interest**
- `.devcontainer/Dockerfile` — custom image instructions (installs Python runtime base image, JRE, Node.js)
- `.devcontainer/devcontainer.json` — devcontainer configuration (build, run args, containerEnv)
- `.devcontainer/.placeholder-env` — example environment variables (copy to `.devcontainer/.env` and populate locally)
- `LICENSE` — project license (MIT by default)

**Quickstart (VS Code)**
1. Copy and populate the local env file:

   ```bash
   cp .devcontainer/.placeholder-env .devcontainer/.env
   # Edit .devcontainer/.env to add any secrets/local values
   ```

2. Open this folder in VS Code and use "Reopen in Container" (or rebuild) to create the devcontainer.

**Quickstart (Docker CLI build & test)**
- Build the image (optional test outside VS Code):

  ```bash
  docker build -f .devcontainer/Dockerfile -t test-python-java .
  ```

- Check installed runtimes:

  ```bash
  docker run --rm test-python-java python --version
  docker run --rm test-python-java java -version
  docker run --rm test-python-java node --version
  ```

**Environment variables**
- Use `.devcontainer/.env` for secrets and local configuration. The devcontainer is configured to pass the env file into the container via `runArgs`.
- Do not commit `.devcontainer/.env` to version control.
- You can also set or override values in `devcontainer.json` via `containerEnv`.

**Version pinning & changes**
- Python: provided by the base image referenced in the Dockerfile (currently `mcr.microsoft.com/devcontainers/python:3.12-bookworm`). Change the `FROM` line to pin another Python image.
- Java: Dockerfile installs OpenJDK 17.
- Node.js: installed using NodeSource setup script for the active LTS. To pin a specific major, change the NodeSource setup URL (e.g., `setup_20.x`).

**Notes & recommendations**
- Consider using a secrets manager (GitHub Secrets, Vault, etc.) for sensitive values instead of local `.env` files when collaborating.

**License**
This template is provided under the MIT License. See `LICENSE` for details.
