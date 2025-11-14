# AI-Assisted Interview Preparation - Backend

This repository contains the backend API for the AI-Assisted Interview Preparation App.  
Built with **Flask**, **SQLAlchemy**, and **PostgreSQL**, it provides endpoints for:

- User authentication (JWT)
- Content submission and management
- AI-generated feedback and evaluation
- Personalized recommendations
- Admin analytics

Background tasks (audio transcription, AI evaluation) are handled with **Celery + Redis**.

## Tech Stack

- Python 3.11+
- Flask
- Flask-JWT-Extended
- SQLAlchemy + Alembic
- Celery + Redis
- PostgreSQL
- OpenAI API (AI feedback)

## Getting Started

1. Clone the repo  
2. Create a virtual environment  
3. Install dependencies: `pip install -r requirements.txt`  
4. Configure environment variables  
5. Run Flask app: `python run.py`  
6. Start Celery worker: `celery -A celery_tasks worker --loglevel=info`

