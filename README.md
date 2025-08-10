# GLM 4.5 Air Chat Web App

A modern web application that provides a chat interface for interacting with the GLM 4.5 Air AI model through OpenRouter API.

## Features

- 🤖 Chat with GLM 4.5 Air AI model
- 💬 Modern, responsive chat interface
- 🎨 Beautiful gradient design
- 📱 Mobile-friendly layout
- ⚡ Real-time messaging
- 🔄 Loading indicators
- ❌ Error handling

## Setup Instructions

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. **Clone or download the project files**
   ```bash
   # Make sure you have these files:
   # - app.py
   # - requirements.txt
   # - templates/index.html
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Open your browser**
   - Navigate to: `http://localhost:5000`
   - Start chatting with the AI!

## Usage

1. Type your message in the input field at the bottom
2. Press Enter or click the send button
3. Wait for the AI response
4. Continue the conversation!

### Keyboard Shortcuts

- **Enter**: Send message
- **Shift + Enter**: New line in message

## API Configuration

The app is pre-configured with your OpenRouter API key for the GLM 4.5 Air model. The configuration is in `app.py`:

```python
OPENROUTER_API_KEY = "your-api-key-here"
MODEL_NAME = "z-ai/glm-4.5-air:free"
```

## Troubleshooting

### Common Issues

1. **Port already in use**
   - Change the port in `app.py`: `app.run(debug=True, host='0.0.0.0', port=5001)`

2. **API errors**
   - Check your internet connection
   - Verify the API key is correct
   - Check OpenRouter API status

3. **Dependencies not found**
   - Make sure you installed requirements: `pip install -r requirements.txt`

### Error Messages

The app provides helpful error messages for:
- Network connectivity issues
- API rate limits
- Invalid requests
- Server errors

## Project Structure

```
QaLam01/
├── app.py                 # Flask backend server
├── requirements.txt       # Python dependencies
├── README.md             # This file
└── templates/
    └── index.html        # Frontend interface
```

## Technical Details

- **Backend**: Flask (Python web framework)
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **API**: OpenRouter API with GLM 4.5 Air model
- **Styling**: Modern CSS with gradients and animations
- **Icons**: Font Awesome

## License

This project is open source and available under the MIT License.
