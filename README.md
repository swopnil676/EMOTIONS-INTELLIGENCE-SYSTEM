# 🧠 Moodline — Emotion Intelligence System

<p align="center">
  <i>A glimpse of Moodline — AI-powered emotion detection and probability visualization.</i>
</p>

<p align="center">
  An AI-powered text emotion detection system built using Deep Learning and FastAPI.
</p>

<p align="center">
  <a href="https://emotions-intelligence-system.onrender.com">🌐 Live Demo</a> •
  <a href="https://github.com/swopnil676/EMOTIONS-INTELLIGENCE-SYSTEM">📂 GitHub Repository</a>
</p>

---

## 🖥️ Application Preview

<p align="center">
  <img src="<img width="1092" height="901" alt="moodline-demo" src="https://github.com/user-attachments/assets/f0132017-d0a1-4ced-939d-09c269839772" />
" alt="Moodline Emotion Intelligence System" width="100%">
</p>

## 🌐 Live Demo

**Try the application:** https://emotions-intelligence-system.onrender.com

Moodline analyzes text entered by users and identifies the emotion expressed in the sentence. It predicts one of six emotions and displays the prediction confidence along with a probability-based breakdown.

## ✨ Features

- 🧠 **Deep Learning:** Emotion classification using a trained Bidirectional GRU (BiGRU) model.
- 💬 **Text Analysis:** Analyze sentences and paragraphs up to 2,000 characters.
- 🎭 **Six Emotion Categories:** Detects Joy, Sadness, Love, Anger, Fear, and Surprise.
- 📊 **Confidence Score:** Displays the confidence of the predicted emotion.
- 📈 **Emotion Breakdown:** Visualizes the probability distribution across all six emotions.
- ⚡ **FastAPI Backend:** Provides REST API endpoints for real-time predictions.
- 🎨 **Interactive UI:** Clean, modern, and responsive web interface.
- 🚀 **Cloud Deployment:** Deployed using Render.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Model Architecture | Bidirectional GRU (BiGRU) |
| NLP Preprocessing | Regex, Keras Tokenizer |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Data Processing | NumPy |
| Serialization | Pickle |
| Deployment | Render |

## 🎭 Supported Emotions

The model classifies text into the following six emotion categories:

| Emotion | Emoji |
|---|---|
| Joy | 😄 |
| Sadness | 😢 |
| Love | ❤️ |
| Anger | 😠 |
| Fear | 😨 |
| Surprise | 😲 |

## ⚙️ How It Works

The application follows a simple NLP and deep learning inference pipeline.

1. **User Input:** The user enters a sentence or paragraph.
2. **Text Preprocessing:** Converts text to lowercase, removes apostrophes, special characters, and extra whitespace.
3. **Tokenization:** Converts the cleaned text into numerical sequences using the trained Keras Tokenizer.
4. **Sequence Padding:** Pads sequences to a fixed length of 50.
5. **Model Prediction:** The trained BiGRU model generates probabilities for all six emotion categories.
6. **Emotion Classification:** Selects the emotion with the highest predicted probability.
7. **Result Visualization:** Displays the predicted emotion, confidence score, and probability breakdown.

## 🏗️ Project Structure

```text
EMOTIONS-INTELLIGENCE-SYSTEM/
│
├── Artifacts/
│   ├── BiGRU_Model.keras
│   └── tokenizer.pkl
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── final_clean.ipynb
├── main.py
├── requirements.txt
├── runtime.txt
└── README.md
```

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/swopnil676/EMOTIONS-INTELLIGENCE-SYSTEM.git
```

### 2. Navigate to the Project Directory

```bash
cd EMOTIONS-INTELLIGENCE-SYSTEM
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows (PowerShell):**

```powershell
venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the FastAPI Server

```bash
python -m uvicorn main:app --reload
```

### 7. Open the Application

Visit:

- **Web Application:** http://127.0.0.1:8000/
- **Swagger API Documentation:** http://127.0.0.1:8000/docs
- **Health Check:** http://127.0.0.1:8000/health

**Note:** Make sure the trained BiGRU model and tokenizer files are available in the `Artifacts/` directory before starting the application.

## 🔌 API Documentation

The backend is powered by FastAPI and provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Serves the web application |
| GET | `/health` | Checks server and model status |
| POST | `/predict` | Predicts the emotion from input text |

### Prediction API

**Endpoint:**

```http
POST /predict
```

**Request Body:**

```json
{
    "text": "I am so happy and excited today!"
}
```

**Response Example:**

```json
{
    "text": "I am so happy and excited today!",
    "predicted_emotion": "joy",
    "confidence": 0.95,
    "all_probabilities": {
        "anger": 0.01,
        "fear": 0.01,
        "joy": 0.95,
        "love": 0.02,
        "sadness": 0.005,
        "surprise": 0.005
    }
}
```

*The probability values above are illustrative examples, not actual model output.*

### Health Check Response

```json
{
    "status": "Server is running",
    "model_loaded": true
}
```

## 🧪 Model Development

The machine learning workflow and model experimentation are documented in the Jupyter Notebook:

`final_clean.ipynb`

The notebook covers the development and evaluation of the BiGRU-based emotion classification model.

The trained model is saved in Keras format and loaded by the FastAPI application for inference.

## 📌 Future Improvements

- Improve prediction accuracy and model generalization.
- Add multilingual emotion detection.
- Explore transformer-based NLP architectures.
- Add emotion analysis for longer text inputs.
- Improve model evaluation and explainability.

## 👨‍💻 Author

**Swopnil Biswas**

- GitHub: [@swopnil676](https://github.com/swopnil676)
- LinkedIn: [Swopnil Biswas](https://www.linkedin.com/in/swopnilbiswas/)

---

⭐ If you find this project interesting, consider giving the repository a star!

<p align="center">
  Built with ❤️ using Python, Deep Learning, and FastAPI.
</p>
