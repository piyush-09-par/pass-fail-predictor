# Pass-or-fail predictor

A small web app that estimates the chance that a student passes an exam (final score 40 or more) from
five study habits. It is a practice project built on made-up data.

Teachers or students could use it to learn how study habits relate to a prediction, and where such a model goes wrong.

## About the model

- Model: logistic regression (scikit-learn), trained on 400 made-up students.
- Inputs: study hours per week, attendance, sleep hours, practice tests taken, previous score.
- Output: the chance of passing, and "likely to pass" or "at risk of failing".
- Test results (80 students the model never saw): accuracy 0.900 (always guessing "pass": 0.775), recall for fail 0.667 (12 of 18 failing students found).

Full details, weaknesses and fairness concerns: see [model-report.pdf](model-report.pdf).
## Demo Video
[Demo video of working app](https://drive.google.com/file/d/1EohdHTye1deN6RHEH2onZRsYzSf5atEv/view?usp=drivesdk)

## Start the app on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# Windows cmd.exe:     .venv\Scripts\activate.bat
# macOS or Linux:      source .venv/bin/activate
pip install -r requirements.txt
python train_model.py        # saves model.joblib and model_info.json
streamlit run app.py         # opens the app in your browser
```

Gradio version: `pip install gradio`, then `python app_gradio.py` and open the address it prints.

## Files

| File | What it is |
|---|---|
| app.py | the Streamlit app |
| app_gradio.py | the same app with Gradio |
| train_model.py | trains, tests and saves the model |
| requirements.txt | the Python packages the app needs |
| ml_student_scores_v1.csv | the made-up training data |
| model-report.pdf | one-page model report |

## Limits

Never use it to make decisions about real students. The data is made up, and the model misses one in three students who fail.
