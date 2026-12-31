# Gemini Chatbot

A simple command-line AI assistant built with Python and Google's Gemini API. Users can interact with the Gemini model directly from the terminal by entering prompts and receiving AI-generated responses.

## Features

- Integrates Google's Gemini API using the official Python SDK.
- Accepts user prompts through the terminal.
- Displays AI-generated responses directly in the terminal.
- Supports continuous conversations through an interactive input loop.
- Allows users to exit using `exit` or `quit`.
- Handles empty inputs.
- Handles missing environment variables.
- Handles API errors gracefully.
- Supports interruption using `Ctrl + C`.

## Technologies Used

- Python 3
- Google Gen AI SDK
- python-dotenv
- Google Gemini API

## Project Structure

```text
gemini-terminal-assistant/
│
├── .env
├── .gitignore
├── main.py
└── requirements.txt
```

## Prerequisites

- Python 3.10 or later.
- A Google AI Studio API key.
- Internet connection.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/adityanathpatil1996/gemini-chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd gemini-terminal-assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment:

**Linux / macOS:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory of the project.

Add the following configuration:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_gemini_model_name
```

Replace the placeholder values with your actual Gemini API key and the model identifier you want to use.

**Getting a Gemini API Key:**

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Navigate to the API key section.
4. Create or obtain an API key.
5. Add the key to your `.env` file.

**Important:** Never upload your `.env` file or expose your API key publicly.

### 6. Configure .gitignore

Make sure your `.gitignore` file contains:

```gitignore
.env
.venv/
__pycache__/
*.pyc
```

This prevents sensitive environment variables and unnecessary generated files from being committed to GitHub.

### 7. Run the Application

```bash
python main.py
```

## Usage

1. Run the application from the terminal.
2. Enter a prompt when the `You:` input appears.
3. Wait while Gemini generates a response.
4. Read the generated response in the terminal.
5. Continue entering prompts to interact with Gemini.
6. Type `exit` or `quit` to terminate the application.

You can also press `Ctrl + C` to interrupt and exit the application.

## Environment Variables

| Variable         | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `GEMINI_API_KEY` | Google Gemini API key used to authenticate API requests. |
| `GEMINI_MODEL`   | Gemini model identifier used for content generation.     |

Both environment variables are required for the application to initialize.

## Error Handling

- Raises an error if the Gemini API key is missing.
- Raises an error if the Gemini model identifier is missing.
- Catches API-related exceptions during content generation.
- Displays error messages when API requests fail.
- Handles keyboard interruption gracefully.

## License

This project is open-source and available under the [MIT License](LICENSE).
