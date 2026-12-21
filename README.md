Magic 8-Ball — Python Project 🔮

A Python-based Magic 8-Ball application with a pink, Gen-Z-inspired web interface and an interactive command-line version.

Features

- Accept questions from users and generate random answers.
- Choose responses randomly using Python's "random.choice()".
- Includes 12 predefined Magic 8-Ball responses.
- Continue asking questions until the user types "quit".
- Handle empty questions with helpful error messages.
- Display question history on the website.
- Connect the frontend to a Python Flask backend.
- Deploy the frontend and backend online.

Requirements

- Python 3.9 or newer
- Flask
- Flask-CORS
- Gunicorn (for deployment)

Setup

Clone the repository:

git clone https://github.com/ghoshsimran8-arch/AscentLabs_Task1.git

Open the project folder:

cd AscentLabs_Task1

Install dependencies:

pip install -r requirements.txt

Run the Website

Run the Flask application:

python backend/app.py

Open the following link in your browser:

http://127.0.0.1:5000

Run the Terminal Version

Run the Python command-line program:

python magic8ball.py

Enter a question to receive a random answer. Type "quit" to exit the program.

Both interfaces use the same Python response collection in "backend/responses.py".

All Possible Magic 8-Ball Answers

The application randomly selects one of the following 12 responses:

1. Yes, definitely! ✨
2. It's written in the stars! 🌟
3. Ask again later, bestie! 💗
4. Absolutely YES! 💅
5. Nope, not today! 🥲
6. The universe says YES! 🌙
7. Hmm... the future is unclear! 🔮
8. Trust the process, bestie! 🦋
9. 100% YES! 💖
10. Maybe... let's see! 👀
11. Not looking too good! 😭
12. Your wish might come true! ⭐

Project Structure

AscentLabs_Task1/
│
├── backend/
│   ├── __init__.py
│   ├── app.py
│   └── responses.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── screenshots/
│   ├── sample-run.png
│   └── website.png
│
├── magic8ball.py
├── requirements.txt
├── README.md
└── .gitignore

## Screenshots

### Magic 8-Ball — Terminal Sample Run

The screenshot below shows two questions, their randomly generated answers, and the `quit` command.

![Magic 8-Ball Terminal Sample Run](screenshots/sample-run.jpg)

Live Project

- Website: https://cosmic-answer.netlify.app
- Python Backend: https://cosmicoracle.onrender.com
- GitHub Repository: https://github.com/ghoshsimran8-arch/AscentLabs_Task1

Skills Practised

Python variables, user input, loops, conditional statements, random selection, functions, input validation, Flask, API integration, HTML, CSS, JavaScript, Git, GitHub and application deployment.

Internship

Ascent Labs — Python Programming Internship

Task 1: Magic 8-Ball