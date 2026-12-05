## Usage

You can run the Worker defined by your new project by executing `wrangler dev` in this
directory. This will start up an HTTP server and will allow you to iterate on your
Worker without having to restart `wrangler`.

### Types and autocomplete

This project also includes a pyproject.toml with some requirements which
set up autocomplete and type hints for this Python Workers project.

To get these installed you'll need `uv`, which you can install by following
https://docs.astral.sh/uv/getting-started/installation/.

Once `uv` is installed, you can run the following:

```
uv venv
uv sync
```

Then point your editor's Python plugin at the `.venv` directory. You should then have working
autocomplete and type information in your editor.

## Set up
You can run Python directly on Cloudflare using **Python Workers**, which are generally available as a first-class language on the Cloudflare Developer Platform. Cloudflare provides a dedicated CLI tool called **`pywrangler`** to handle local development, dependencies, and deployment.

### 1. Prerequisites

Install both of these before starting:

* **[uv](https://docs.astral.sh/uv/)** (Python package and environment manager)
* **Node.js** (required by the underlying Workers toolchain)

### 2. Initialize a Python Worker project

Run the bootstrap command in your terminal to scaffold a new project:

```bash
uvx --from workers-py pywrangler init my-python-app
cd my-python-app

```

This creates a `pyproject.toml` (for Python dependencies), a `wrangler.jsonc` config file (with the required `python_workers` compatibility flag), and a `src/` folder for your code.

### 3. Write your Python code

Your entry point (typically `src/worker.py`) defines a `Default` class that extends `WorkerEntrypoint`. A minimal HTTP handler looks like this:

```python
from workers import WorkerEntrypoint, Response

class Default(WorkerEntrypoint):
    async def fetch(self, request):
        return Response("Hello from Python on Cloudflare!")

```

If you need third-party libraries (like `fastapi`, `httpx`, or `requests`), add them to `pyproject.toml`—`pywrangler` resolves and bundles them automatically.

### 4. Test locally and deploy

Start a local dev server to test your code:

```bash
uv run pywrangler dev

```

When it's working, deploy it to Cloudflare:

```bash
uv run pywrangler deploy

```

Once deployed, you can attach it to a custom subdomain (like `api.kristinkellerman.org`) from the Worker's **Settings > Domains & Routes** tab in the Cloudflare dashboard, or by adding a `routes` entry in `wrangler.jsonc`.

---

**When to use something else:** Python Workers run on Cloudflare's edge runtime and are ideal for APIs, webhooks, cron jobs, and lightweight backend logic. If your code relies on heavy native C extensions, GPU compute, or long-running background scripts, look at **Cloudflare Sandboxes / Containers** instead, which let you run a standard Python `Dockerfile`.

## GitHub Build Integration

### GitHub Cloudflare Permission

In GitHub, go to Settings - Applications - Installed GitHub Apps - Cloudflare Workers and Pages - Configure. Under Repository access, confirm your repository is explicitly selected (or set to All repositories) and click Save. If it is already selected, disconnect and reconnect the Git repository inside Cloudflare under Settings - Build.
Verification: Push a small test commit (such as a comment change in my-python-app/src/) and check Deployments - View build history in Cloudflare to confirm a new build appears.

### Cloudflare Workers Builds (Native Git Integration)
If you prefer not to manage a YAML file or API tokens, you can connect your repository directly inside Cloudflare:   
- Open your Worker in the Cloudflare dashboard under Workers & Pages.
- Go to Settings > Build and connect your GitHub repository.
- Set the Deploy command to `uv run pywrangler deploy` (and leave the build command blank, since pywrangler handles dependency packaging and deployment in one step).   
iMasters
