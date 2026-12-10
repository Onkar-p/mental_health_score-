# MindCare.ai – Mental Health Score Predictor

MindCare.ai is a Flask web application that estimates a student's mental well-being score (0–10) from lifestyle, study, sleep, stress, and social-media habits. It is an educational machine-learning estimate, **not a medical diagnosis**.

## Run locally

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. Keep `Mental_Health_Model.pkl` in the repository root beside `app.py`.

## Deploy to Vercel

This repository includes a Vercel Python serverless entry point at `api/index.py` and a rewrite configuration in `vercel.json`. The rewrite sends page, static-asset, health-check, and prediction requests through the Flask app.

1. Push this repository to GitHub.
2. In the Vercel dashboard, choose **Add New → Project** and import `Onkar-p/mental_health_score-`.
3. Keep the project root directory as `./`.
4. Leave the Build Command and Output Directory at their defaults (no custom frontend build is required).
5. Deploy. Vercel installs the Python packages from `requirements.txt`.
6. After deployment, check `https://YOUR-VERCEL-DOMAIN/health`. It should return JSON with `status: "ok"`, then test a prediction from the home page.

### Deployment notes

- The trained model file is required at runtime and is explicitly included in the Vercel function bundle by `vercel.json`. Keep it in the repository root.
- The model was serialized with a particular Python/scikit-learn environment. If Vercel reports a pickle or scikit-learn compatibility error during startup, deploy with the same scikit-learn version used when the model was trained. Do not blindly upgrade scikit-learn without re-exporting and testing the model.
- Vercel serverless functions can cold-start, especially while loading the model and ML dependencies. The first request may take longer than later requests.
- The application does not need Gunicorn on Vercel; `gunicorn` remains in `requirements.txt` for compatibility with other hosting platforms.

## API

- `GET /` – assessment page
- `GET /health` – lightweight health check
- `POST /predict` – validates submitted JSON and returns `predicted_mental_health_score`

## Project structure

```text
api/index.py             Vercel serverless entry point
app.py                   Flask routes and model inference
Mental_Health_Model.pkl  Trained model artifact
templates/index.html     Assessment interface
static/style.css         UI styles
static/script.js         Form validation and API calls
requirements.txt         Python dependencies
vercel.json              Vercel routing and runtime file inclusion
```
