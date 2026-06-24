# AI Chatbot — Rule-Based Chatbot with Web Interface

A Python Flask web application that powers a rule-based chatbot using **NLTK** (Natural Language Toolkit). Users interact through a modern chat UI in the browser — messages are sent to the Flask backend, processed using regex-based NLTK pattern matching, and responses are returned in real time.

---

## Features

- **Rule-Based NLP** — Uses NLTK's `Chat` utility with regex pattern matching and reflections
- **Real-Time Chat** — Messages sent via `fetch` API without page reload
- **Timestamped Messages** — Every message shows the time it was sent
- **Enter Key Support** — Send messages by pressing Enter or clicking Send
- **Greeting & Joke Support** — Responds to greetings, name queries, help requests, and jokes
- **Graceful Fallback** — Returns a polite fallback for unrecognised input
- **Responsive UI** — Works on desktop and mobile browsers
- **Purple Gradient Design** — Sleek modern chat window with animated message bubbles

---

## Project Structure

```
Chatbot/
├── app.py              # Flask app — chat API + NLTK rule-based chatbot
├── requirements.txt    # Python dependencies
├── templates/
│   └── index.html      # Chat window UI
└── static/
    ├── style.css       # Chat styling (gradient, bubbles, animations)
    └── script.js       # Fetch API — sends messages, displays responses
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| NLP Engine | NLTK (`nltk.chat.util.Chat`, `reflections`) |
| Frontend | HTML, CSS, JavaScript |
| API | REST (JSON over HTTP POST) |

---

## How It Works

1. User types a message and clicks **Send** (or presses **Enter**)
2. `script.js` sends a `POST /chat` request with `{ "message": "..." }`
3. Flask passes the text to `RuleBasedChatbot.respond()`
4. NLTK matches the input against regex patterns in the `pairs` list
5. A matching response is returned as JSON `{ "response": "..." }`
6. The response is displayed as a timestamped bot bubble in the chat window

---

## Supported Chat Patterns

| You say | Bot replies |
|---------|------------|
| `hi` / `hello` / `hey` | Greeting response |
| `my name is John` | `Hello John! How can I assist you?` |
| `what is your name?` | `I am your friendly chatbot!` |
| `how are you?` | Status reply |
| `tell me a joke` | Tells a joke |
| `can you help with ...` | `Sure! How can I assist you with ...?` |
| `bye` / `exit` | Farewell message |
| anything else | Polite fallback |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/BRIJESHTHEPOWER/chatbot.git
cd chatbot
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the app

```bash
python app.py
```

Visit `http://localhost:5000` in your browser.

---

## Add Custom Responses

Edit the `pairs` list in [app.py](app.py) to add your own patterns:

```python
pairs = [
    [r"your pattern here", ["Response 1", "Response 2"]],
    # Multiple responses are chosen randomly
]
```

NLTK uses `%1`, `%2`, etc. to insert captured regex groups into responses:

```python
[r"my name is (.*)", ["Hello %1! Nice to meet you."]]
```

---

## API Reference

### `POST /chat`

**Request:**
```json
{ "message": "hello" }
```

**Response:**
```json
{ "response": "Hi there! How may I assist you?" }
```

---

## Requirements

```
Flask==2.3.0
nltk==3.8.1
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).
