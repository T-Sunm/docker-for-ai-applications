# Docker for AI Applications

This project uses a FastAPI backend and a Streamlit frontend for Iris classification, OCR, and object detection. Docker Compose builds the application images, prepares the models, and starts the services.

![Overview of the Docker Compose stack](assests/overview.png)

The browser opens the Streamlit frontend, which sends requests to the backend. The `prepare-models` service stores model artifacts in the `model-artifacts` volume. Compose starts the backend after preparation succeeds, then starts the frontend when the backend is healthy.

## How the Docker setup works

- `backend/Dockerfile` and `frontend/Dockerfile` use separate build and runtime stages. They install dependencies before copying application code so Docker can reuse cached build steps when only the code changes.
- `compose.yaml` builds `backend:1.0` and `frontend:1.0`. The backend mounts `model-artifacts` read-only and serves requests on port `8000`; the frontend reaches it through the Compose network and serves the UI on port `8501`.
- `compose.release.yaml` uses registry images instead of building from source. Set `REGISTRY_NAMESPACE` before using that configuration.

## Requirements

- Docker with Docker Compose for the container workflow
- [uv](https://docs.astral.sh/uv/) for running the services locally
- Internet access for the first model download

## Run with Docker Compose

From the repository root:

```powershell
docker compose up --build -d
docker compose ps
```

Open <http://localhost:8501> for the UI or <http://localhost:8000/docs> for the API. The first run may take time while `prepare-models` downloads the models. Its artifacts stay in the named volume when the containers stop.

If model preparation fails, check its logs:

```powershell
docker compose logs prepare-models
```

Stop the stack with `docker compose down`. This keeps the model volume for later runs.

## Run locally

### Backend

From the repository root, install the backend dependencies and prepare the models:

```powershell
cd backend
uv sync
uv run python scripts\prepare_models.py
```

The model artifacts are stored in `backend/model-data/`.

Start the API:

```powershell
uv run uvicorn main:app --app-dir app --port 8000
```

Open <http://127.0.0.1:8000/docs> for the API documentation.

### Frontend

Open another terminal in the repository root and run:

```powershell
cd frontend
uv init --bare --python 3.11
uv add -r requirements.txt
uv run streamlit run app.py
```

Open <http://localhost:8501> if Streamlit does not open the page automatically.

The frontend's `uv init` and `uv add` commands are needed only for its first setup. The backend already has a `pyproject.toml` and lockfile, so use `uv sync` there. Model preparation is only needed once unless the model artifacts change. For later runs, start each service with its `uv run` command.

For the full walkthrough, see [the tutorial](docs/tutorial.md).
