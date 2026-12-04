# IBM Bob Project Instructions

## Mission
Maintain and improve an educational AI-powered phishing email detection system.
The application must remain safe, explainable, testable, and easy to demonstrate.

## Architecture
- `app/main.py`: FastAPI application and API endpoints.
- `app/model.py`: model training, loading, and text feature pipeline.
- `app/security_features.py`: transparent phishing indicators.
- `app/templates/index.html`: dashboard UI.
- `app/static/`: CSS and browser JavaScript.
- `data/training_emails.csv`: small demonstration dataset.
- `scripts/train_model.py`: reproducible training command.
- `tests/`: API tests.

## Engineering Rules
1. Never claim the model is perfect or suitable for production without validation.
2. Preserve user privacy. Do not add external logging of email contents.
3. Validate all request input through Pydantic.
4. Add or update tests for behavior changes.
5. Keep secrets in environment variables; never commit credentials.
6. Run `pytest -q` before marking a coding task complete.
7. Run `python scripts/train_model.py` after changing training data or features.
8. Keep the API response backward compatible unless the task explicitly requires a breaking change.

## Definition of Done
- Application starts with `uvicorn app.main:app --reload`.
- `GET /health` returns HTTP 200.
- `POST /api/predict` returns a label, risk score, indicators, and recommendation.
- Tests pass.
- README remains accurate.
