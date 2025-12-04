# Email Spam Classifier

A simple machine learning project to classify emails as **spam** or **not spam (ham)** using Python and scikit-learn.

---

## **Project Overview**

This project demonstrates:
- Preprocessing email text data
- Extracting features using **TF-IDF**
- Training a **Naive Bayes** model
- Evaluating model performance
- Predicting if a new email is spam or not

---

## **Dataset**

The dataset `spam_data.csv` contains 30 sample emails:

| Label | Text |
|-------|------|
| spam  | Congratulations! You've won a $1000 Walmart gift card. Click here to claim now! |
| ham   | Hey, are we still meeting tomorrow for the project? |
| ...   | ... |

- `spam` → unwanted/promotional emails  
- `ham` → normal emails  

---

## **Installation**

1. Clone or download this repository  
2. Navigate to the project folder in VS Code  
3. Create a virtual environment (optional but recommended):
    ```bash
    python -m venv venv
    ```
4. Activate the virtual environment:
    - **Windows:** `venv\Scripts\activate`
    - **Mac/Linux:** `source venv/bin/activate`
5. Install required packages:
    ```bash
    pip install -r requirements.txt
    ```

---

## **Usage**

1. Ensure `spam_data.csv` is in the project folder  
2. Run the model:
    ```bash
    python model.py
    ```
3. Output will show:
   - Accuracy  
   - Precision, Recall, F1-score  
   - Prediction for test emails  

---

## **Example Prediction**

```python
test_email = ["Congratulations! You won a FREE iPhone!"]
test_vec = vectorizer.transform(test_email)
print(model.predict(test_vec))  # Output: ['spam']
