# Connect Claude Code in Google Colab

This repository provides a complete setup for connecting and using Claude (Anthropic's AI) in Google Colab notebooks.

## 🚀 Quick Start

1. **Open the notebook in Google Colab:**
   - Upload `claude_colab_integration.ipynb` to Google Colab
   - Or use the Colab button if hosted on GitHub

2. **Get your Anthropic API Key:**
   - Visit [Anthropic Console](https://console.anthropic.com/)
   - Sign up or log in
   - Generate an API key

3. **Set up the API key in Colab:**
   - Go to Tools > Secrets in Google Colab
   - Add a new secret named `ANTHROPIC_API_KEY`
   - Paste your API key

4. **Run the notebook!**
   - Execute cells sequentially to install packages and connect to Claude

## 📁 Repository Contents

- **`claude_colab_integration.ipynb`**: Main notebook with examples and tutorials
- **`claude_helper.py`**: Python helper utilities for Claude API interactions
- **`README.md`**: This file

## ✨ Features

The notebook includes:

- ✅ Basic Claude API setup and authentication
- ✅ Simple chat function for single messages
- ✅ Conversation class with history management
- ✅ Code generation examples
- ✅ Data analysis examples
- ✅ Interactive chat interface
- ✅ Streaming responses for real-time output
- ✅ Multiple model options (Sonnet, Haiku)

## 📚 Usage Examples

### Basic Chat
```python
response = chat_with_claude("Hello! Please introduce yourself briefly.")
print(response)
```

### Conversation with History
```python
chat = ClaudeChat(client)
response = chat.send_message("What's the capital of France?")
response = chat.send_message("What's the population of that city?")
```

### Streaming Responses
```python
stream_chat("Tell me a short story about a robot learning to code.")
```

## 🎯 Available Claude Models

- **Claude Sonnet 4.5** (`claude-sonnet-4-5-20250929`): Latest, most capable model
- **Claude Sonnet 3.5** (`claude-3-5-sonnet-20241022`): Previous generation
- **Claude Haiku 3.5** (`claude-3-5-haiku-20241022`): Faster, more efficient

## 💡 Best Practices

1. **Security**: Always use Colab Secrets for API keys
2. **Cost Management**: Monitor token usage
3. **Model Selection**: Use Sonnet for complex tasks, Haiku for simple/fast tasks
4. **History Management**: Clear conversation history when changing topics

## 🔗 Resources

- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Claude API Reference](https://docs.anthropic.com/en/api/messages)
- [Python SDK Documentation](https://github.com/anthropics/anthropic-sdk-python)
- [Get API Key](https://console.anthropic.com/)

## 🤝 Contributing

Feel free to open issues or submit pull requests with improvements!

## 📝 License

MIT License - feel free to use this for your projects!
