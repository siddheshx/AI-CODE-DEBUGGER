# AI Code Debugger & Explainer

A Flask web application that uses Google Gemini AI to analyze code, find bugs, generate quizzes, and convert code between programming languages.

## Features

- **Code Analysis**: Submit code and get explanations of bugs and bad practices
- **Bug Logging**: Automatically tracks and logs detected bugs
- **Quiz Generation**: Generate quizzes based on detected bugs
- **Code Conversion**: Convert code between Python, Java, C++, and C

## Prerequisites

- Python 3.7 or higher
- A Google Gemini API key (optional - a default key is provided)

## Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd /Users/siddheshdeshmukh/Downloads/Hackathon
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up API Key (optional):**
   The application includes a default API key, but you can set your own:
   ```bash
   export GEMINI_API_KEY="your-api-key-here"
   ```
   Or on Windows:
   ```bash
   set GEMINI_API_KEY=your-api-key-here
   ```

## Running the Application

1. **Start the Flask server:**
   ```bash
   python app.py
   ```
   The server will start on `http://localhost:5001`

2. **Open the web application:**
   - Open `index.html` in your web browser (the app will connect to `http://localhost:5001`)

3. **Access the application:**
   - Main page: Open `index.html` in your browser
   - Quiz page: Open `quiz.html` in your browser
   - Conversion page: Open `conversion.html` in your browser

## Usage

1. **Code Analysis:**
   - Enter your code in the text area on the main page
   - Click "Send" or press Enter
   - View the AI-generated explanation of bugs and issues

2. **Bug Log:**
   - View detected bugs in the sidebar
   - Bugs are automatically saved to `bug_log.csv`

3. **Generate Quiz:**
   - Click "Take Quiz" in the sidebar
   - The quiz is generated based on your bug log history

4. **Code Conversion:**
   - Click "Code Conversion" in the sidebar
   - Select source and target languages
   - Paste your code and convert it

## API Endpoints

- `POST /explain-code` - Analyze code and find bugs
- `GET /bug-log` - Retrieve bug log
- `GET /generate-quiz` - Generate quiz from bug log
- `POST /convert-code` - Convert code between languages

## Files

- `app.py` - Flask backend server
- `index.html` - Main application page
- `quiz.html` - Quiz generation page
- `conversion.html` - Code conversion page
- `bug_log.csv` - Stores detected bugs
- `requirements.txt` - Python dependencies

## Troubleshooting

- **Connection Error**: Make sure the Flask server is running on port 5000
- **API Errors**: Check your Gemini API key or use the default one provided
- **Module Not Found**: Ensure all dependencies are installed via `pip install -r requirements.txt`


