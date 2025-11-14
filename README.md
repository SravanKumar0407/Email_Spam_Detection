
# **Email Text Classification Web App (Flask + Machine Learning)**

This project is a **Flask-based Web Application** for classifying email content using a machine learning model.
The application provides both a **web interface** and a **REST API endpoint** to make predictions on any given text or email content.

---

## 📌 **Project Overview**

The goal of this project is to deploy a machine learning model through a simple and user-friendly web interface.
Users can enter any email/message, and the application returns the predicted category (e.g., spam/ham, phishing, abusive, etc. depending on your model).

The prediction is done using the function `model_predict()` located in **utils.py**, which processes the input text and returns the prediction label.

This project demonstrates:

* Flask app development
* Machine learning model serving
* API creation
* HTML frontend integration
* Real-time text classification

---

## ✨ **Features**

### ✔ Web Interface (UI)

* User enters email/content in a form
* Model predicts in real time
* Prediction displayed on same page
* Clean and simple interface

### ✔ REST API Endpoint

* Accepts POST requests with JSON
* Returns prediction in JSON format
* Can be used for mobile apps, automation, or other systems

### ✔ Modular ML Pipeline

* Model logic separated in `utils.py`
* Flask only handles request/response
* Easy to plug-in any ML/NLP model

### ✔ Cross-platform Deployment

* Works on Windows, Linux, macOS
* Deployable on Render, Railway, AWS, Docker, Heroku, etc.

---

## 🧩 **Project Structure**

```
📁 project-folder/
│── app.py               # Flask application
│── utils.py             # ML model loading & prediction logic
│── templates/
│     └── index.html     # Web UI
│── static/              # CSS/JS (optional)
│── model/               # Saved machine learning model
│── requirements.txt     # Dependencies
│── README.md
```

---

## 🚀 **How It Works**

### 1️⃣ Web Route (UI)

```
GET /
```

Renders the homepage (`index.html`).

### 2️⃣ Prediction Route (Form Submission)

```
POST /predict
```

* Reads the text from the form
* Runs prediction
* Displays result on webpage

### 3️⃣ API Route (JSON Input)

```
POST /api/predict
```

Example JSON body:

```json
{
  "content": "Your message goes here..."
}
```

API Response:

```json
{
  "prediction": "Spam",
  "email": "Your message goes here..."
}
```

---

## 💻 **Technologies Used**

| Technology                       | Purpose                      |
| -------------------------------- | ---------------------------- |
| **Python**                       | Main programming language    |
| **Flask**                        | Web framework                |
| **HTML/CSS**                     | Frontend                     |
| **Machine Learning Model**       | Email/content classification |
| **scikit-learn / NLP libraries** | Based on your model          |
| **Jinja2**                       | Template rendering           |

---

## 🛠 **Installation & Setup**

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Flask app

```bash
python app.py
```

### 4. Open your browser

```
http://127.0.0.1:8080/
```

---

## 📡 **Example API Usage**

### Using Python

```python
import requests

url = "http://127.0.0.1:8080/api/predict"
payload = {"content": "Hello, this is a test email."}

response = requests.post(url, json=payload)
print(response.json())
```

### Using cURL

```bash
curl -X POST http://127.0.0.1:8080/api/predict \
-H "Content-Type: application/json" \
-d "{\"content\": \"This is an email example\"}"
```

---

## 📚 **Use Cases**

* Spam message detection
* Email classification
* Toxic/abusive content filtering
* Text categorization
* Customer feedback analysis
* NLP model deployment demo

---

## 🔮 **Future Enhancements**

* Add Bootstrap UI for a modern interface
* Add multiple label support
* Add confidence/probability scores
* Deploy using Docker for production
* Add authentication for API access

