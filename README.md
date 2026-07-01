# AI-Powered Language Translation Tool

An elegant, modern, responsive AI-powered language translation web application built with Python (Flask) and JavaScript. This tool leverages the `deep-translator` library to provide seamless translation services across multiple global languages using an intuitive, user-friendly interface.

# 🚀 Features

* **Real-time AI Translation:** Quick translation processing using reliable underlying translation layers.
* **Modern UI/UX:** A clean, card-based interface with premium gradient styling, smooth interactive states, and Google Fonts integration.
* **Fully Responsive:** Optimizes seamlessly for desktops, tablets, and smartphones using CSS grid configurations.
* **Feature Highlights Section:** Clean presentation showcases for advanced feature badges (e.g., Accuracy, Speed, and Global Language support).

---

## 🛠️ Tech Stack

* **Backend:** Python, Flask
* **Translation Core:** deep-translator
* **Frontend:** HTML5, CSS3, JavaScript (Fetch API)
* **Fonts/Icons:** FontAwesome & Poppins (Google Fonts)

---

## 📦 Project Structure

```text
codealpha_language-translation-tool-main/
│
├── app.py                # Flask application backend
├── requirements.txt      # Python package dependencies
├── README.md             # Project documentation
│
├── templates/
│   └── index.html        # Main frontend UI template
│
└── static/
    └── style.css         # Component styling & media queries

    🔧 Installation & Setup
Follow these steps to run the translation tool locally on your machine:
1. Clone or Extract the Project
Ensure your project files are structured in a local working directory.

2. Set Up a Virtual Environment (Recommended)
Open your terminal in the project directory and create a virtual environment to isolate dependencies:

Bash
## Create virtual environment
python -m venv .venv

# Activate on Windows:
.venv\Scripts\activate

# Activate on macOS/Linux:
source .venv/bin/activate
3. Install Dependencies
Install all required packages listed in the requirements.txt file:

Bash
pip install -r requirements.txt
4. Run the Server
Launch the Flask development server:

Bash
python app.py
5. Access the Application
Once the server is running, open your favorite web browser and navigate to:

Plaintext
[http://127.0.0.1:5000](http://127.0.0.1:5000)
💡 How It Works
Input text: Type or paste the content you want to translate into the left-hand text area.

Select languages: Choose your desired source language (or set it to Auto-Detect) and your target language.

Translate: Click the Translate button. The frontend makes an asynchronous POST request to the /translate endpoint using JavaScript's Fetch API, fetching and outputting the result dynamically without reloading the web page.