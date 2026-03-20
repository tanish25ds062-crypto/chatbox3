🤖 Simple Python Chatbot
📌 Overview

This project is a basic chatbot built using Python. It interacts with users by recognizing simple keywords and responding with predefined messages.

The chatbot runs in the terminal and uses random responses to make conversations feel more natural.

⚙️ Requirements

No external libraries required ✅
Only built-in Python module is used:

import random
🚀 How It Works

The chatbot waits for user input

It checks if input contains certain keywords

If a match is found → responds with a random message

If no match → gives a default response

Typing exit ends the chat

💬 Supported Commands
User Input	Bot Response Example
hello	Hi there! / Hello!
how are you	I'm fine! / Doing great!
name	I am your chatbot!
bye	Goodbye! / Take care!
exit	Ends the chatbot
🧠 Key Concepts Used

Dictionaries (responses)

Lists (multiple replies)

Loops (while True)

Conditional statements (if-else)

String matching

Random module (random.choice())

▶️ How to Run
python untitled0.py
🧾 Code Structure

responses → predefined chatbot replies

default_responses → fallback replies

chatbot() → main function handling interaction

Infinite loop for continuous chatting

🎯 Features

✅ Simple and easy to understand
✅ Beginner-friendly project
✅ Randomized responses
✅ Continuous conversation loop

🚧 Limitations

❌ Not AI-based (rule-based chatbot)
❌ Only responds to predefined keywords
❌ No memory or learning ability

💡 Future Improvements

Add more keywords & responses

Use NLP libraries (like NLTK or spaCy)

Add GUI using Tkinter

Convert into AI chatbot using OpenAI API

📁 File Included

untitled0.py → Main chatbot script

🙌 Author Note

This project is perfect for beginners to understand how chatbots work using simple Python logic.
