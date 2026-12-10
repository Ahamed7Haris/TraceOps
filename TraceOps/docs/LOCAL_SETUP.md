# Local Linux setup

TraceOps uses a Python 3.12 virtual environment in `.venv/`.
Run these commands from the TraceOps project folder.

## Start the frontend

```bash
./start-ui.sh
```

Open http://localhost:8501. The frontend can run its pipeline locally.

## Start the API (optional separate terminal)

```bash
./start-api.sh
```

The API listens on http://127.0.0.1:8000. API documentation is at `/docs`.
The frontend connects to it automatically when available.

## Run checks

```bash
source .venv/bin/activate
export HF_HOME="$PWD/data/cache/huggingface"
python -m pip check
python -m pytest -q
```

## Provider configuration

For AI-generated responses, add your Groq or Gemini key to `.env` using
`.env.example` as a guide. Keep the keys private. Baseline classification
and evidence retrieval work without a provider key.

## Reinstall on another Linux laptop

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -r requirements.txt
```

The launch scripts keep downloaded models under `data/cache/huggingface/`.
