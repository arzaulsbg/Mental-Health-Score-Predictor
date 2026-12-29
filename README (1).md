# MindCare AI

A HTML, CSS and JavaScript frontend for the Student Mental Health Prediction API. No build step.

## 1. Start the backend
In the folder containing `main.py` and `Mental_Health_Model.pkl`:

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install fastapi uvicorn pandas joblib scikit-learn==1.7.2
uvicorn main:app --port 2200 --reload
```

The model was saved with scikit-learn 1.7.2, so use that version.

## 2. Start the frontend
In a second terminal, inside `mental-health-frontend`:

```bash
python -m http.server 5500
```

Open http://127.0.0.1:5500

## Connecting to another port
The frontend calls `http://127.0.0.1:2200`. If you run uvicorn with `--port 8000`, change `API_BASE_URL` at the top of `js/script.js` to match, then reload the page. CORS is already enabled in `main.py`.

## Test it
1. Submit an empty form: each field shows a message.
2. Enter age 22, Male, India, Undergraduate, 6 study hours, Instagram, Entertainment, 5.5 usage hours, 80 unlocks, 1 activity hour, 7 sleep hours, Medium stress. A score out of 10 appears.
3. Stop uvicorn and submit again: a connection error appears.
4. Press "Reset and predict again": the form clears.

You can also try the API directly at http://127.0.0.1:2200/docs

## Note
The score is the output of a machine learning model for education only. It is not a diagnosis or medical assessment.
