# Personal API

A minimal FastAPI service with three endpoints.

## Run Locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

## Endpoints

| Method | Path | Response |
|--------|------|----------|
| GET | `/` | `{"message": "API is running"}` |
| GET | `/health` | `{"message": "healthy"}` |
| GET | `/me` | `{"name": "...", "email": "...", "github": "..."}` |

## Live URL

http://YOUR_SERVER_IP
