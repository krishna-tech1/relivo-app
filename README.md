# Relivo Mobile App & Backend

Full-stack refugee-support mobile application built with a **Flutter** cross-platform frontend (`frontend/`) and a **FastAPI + SQLAlchemy + PostgreSQL** REST API (`refugee_app_backend/`).

## Tech Stack

- Flutter & Dart (Android, iOS, Web, Desktop)
- FastAPI & Uvicorn
- PostgreSQL & SQLAlchemy
- JWT (`python-jose`) & Argon2/Bcrypt Auth
- Pydantic Validation

## Project Structure

- `frontend/` — Cross-platform Flutter client (`refugee_app`)
- `refugee_app_backend/` — FastAPI REST service, DB models, and production seeding scripts

## Getting Started

```bash
git clone https://github.com/krishna-tech1/relivo-app.git
cd relivo-app/refugee_app_backend && pip install -r requirements.txt
cd ../frontend && flutter pub get && flutter run
```

## License

Licensed under the [MIT License](./LICENSE).
