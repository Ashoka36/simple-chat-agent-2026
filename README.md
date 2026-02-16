# Simple Chat Agent

This is a simple chat agent skeleton designed to be hosted on Render.

## Deployment on Render

1. Create a new "Web Service" on Render.
2. Connect this GitHub repository.
3. Select "Python" as the environment.
4. Build Command: `pip install -r requirements.txt`
5. Start Command: `gunicorn app:app`
6. Click "Deploy".

## API Usage

- `GET /`: Health check.
- `POST /chat`: Send a JSON body like `{"message": "Hello"}` to get a response.
