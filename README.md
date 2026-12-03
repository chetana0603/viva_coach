# Viva Coach

A Flask application for adaptive assessment with teacher-controlled question approval, student registration, timed attempts and result export. The assessment workflow stores answers in PostgreSQL and uses a server-held timer so a refresh preserves the attempt.

| Role | Workflow |
| --- | --- |
| Teacher | Import a roster, configure an exam and blueprint, approve questions and registrations, then export results |
| Student | Create an account from an approved roster entry, register and complete a timed assessment |

Questions can be drafted offline and reviewed by a teacher. The assessment runtime selects from the approved bank and makes zero LLM calls. The Streamlit practice prototype is maintained separately.

## Local development

```bash
git clone https://github.com/chetana0603/viva_coach.git
cd viva_coach
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
export FLASK_APP=wsgi.py
flask db upgrade
python scripts/seed_questions.py
python scripts/create_admin.py
flask run
```

Open http://localhost:5000 with the teacher account you created. Use sample roster data and check approved question counts by concept and difficulty against your exam blueprint before scheduling an assessment.

## Docker

```bash
docker compose up -d --build
docker compose exec web flask db upgrade
docker compose exec web python scripts/create_admin.py
docker compose exec web python scripts/seed_questions.py
```

Configure the deployment environment before starting the containers. Keep operational notes in [docs/maintainer-notes.md](docs/maintainer-notes.md).
