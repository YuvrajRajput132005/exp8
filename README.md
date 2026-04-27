# Experiment 8

Frontend integration with JWT APIs using session-based authentication.

This workspace now includes:

- `frontend/` React UI for login and protected dashboard flows.
- `backend/` Minimal Express JWT API used to test the flow locally.

## What it demonstrates

- `POST /login` issues a JWT when username and password are valid.
- The frontend stores the token in `sessionStorage` for the current browser session.
- `GET /protected` returns protected content only when the Bearer token is valid.
- Logout clears the session token and returns the user to the login page.

## Default credentials

- Username: `admin`
- Password: `admin123`

## Run the backend

```bash
cd backend
npm install
npm start
```

The API runs on `http://localhost:5000`.

## Run the frontend

```bash
cd frontend
npm install
npm start
```

If you want to point the frontend at a different backend URL, set `REACT_APP_API_BASE_URL` before starting the React app.

## Screenshot checklist

- Login screen in the React UI.
- Token visible in `sessionStorage` from DevTools.
- Protected response visible after fetching data.
- Redirect to login when the token is missing or invalid.
- Logout clearing the session.
