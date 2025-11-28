# Gen-AI Simple HTML UI

A simple, single-file HTML chat interface ready to use for simulating LLM chat interactions. Perfect for prototyping and development purposes.

## ⚠️ Important Warning

**This UI is NOT intended for production use.** It is designed as a starting point and development tool for building LLM chat-based applications. Use this as a foundation to develop your own production-ready solution with proper security, error handling, and backend integration.

## Quick Start

1. **Open the file**: Simply open `llm-chat-ui.html` in any modern web browser
2. **Start chatting**: Type a message in the text area and click the Send button (or press Enter)
3. **View responses**: Messages appear on the right (user) and left (LLM responses)
4. **Reset**: Use the Reset button to clear the conversation and start fresh

## Features

- ✅ Single HTML file - no build process required
- ✅ Responsive design with Tailwind CSS
- ✅ Chat interface with message bubbles
- ✅ User messages on the right, LLM responses on the left
- ✅ Auto-scrolling chat window
- ✅ Welcome message display
- ✅ Send and Reset functionality
- ✅ Keyboard shortcuts (Enter to send, Shift+Enter for new line)

## How to Use

### Basic Usage

1. Open `llm-chat-ui.html` in your browser
2. The interface displays a welcome message
3. Type your message in the text area at the bottom
4. Click Send or press Enter to send the message
5. The UI will display your message and simulate an LLM response (currently responds with "hello")

### Customization

To integrate with your own LLM backend:

1. Locate the `sendMessage()` function in the script section
2. Replace the simulated response with your API call:

```javascript
// Replace this section:
setTimeout(() => {
    addMessage('hello', false);
}, 500);

// With your API call:
fetch('your-api-endpoint', {
    method: 'POST',
    body: JSON.stringify({ message: message })
})
.then(response => response.json())
.then(data => {
    addMessage(data.response, false);
});
```

## File Structure

```
Gen-AI-simple-html-ui/
├── llm-chat-ui.html           # Main HTML file with all UI and functionality
├── html_llm_chat_logo.png     # Logo file for the application
└── README.md                  # This file
```

## Browser Compatibility

Works with all modern browsers that support:
- ES6 JavaScript
- CSS Flexbox
- Tailwind CSS (loaded via CDN)

## Development Notes

- Uses Tailwind CSS via CDN for styling
- Pure JavaScript - no frameworks required
- Easy to modify and extend
- Chat history panel included for future implementation

## License

Use freely as a starting point for your LLM chat application development.
