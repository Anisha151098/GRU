# GRU - VM Usage Prediction & Claude Integration

This repository contains two main projects:
1. **VM Usage Prediction** using GRU-based deep learning models
2. **Claude Integration** for Google Colab

---

## 🎯 Project 1: VM Usage Prediction with GRU Models

Predict VM (Virtual Machine) usage based on CPU, memory, and network utilization using advanced deep learning models.

### 🚀 Quick Start - VM Prediction

```bash
# Install dependencies
pip install -r requirements.txt

# Train all models
python train.py
```

### 📊 Models Implemented

1. **Simple GRU**: Basic GRU architecture for baseline performance
2. **BiGRU**: Bidirectional GRU for capturing both forward and backward temporal dependencies
3. **GRU+CNN**: Hybrid architecture combining GRU temporal modeling with CNN feature extraction
4. **CNN-GRU-Attention**: Advanced model with CNN, GRU, and attention mechanism

### 📁 Project Structure

```
GRU/
├── data_loader.py          # Data loading and preprocessing
├── models.py               # Model architectures
├── train.py                # Training and evaluation script
├── requirements.txt        # Python dependencies
├── data/                   # Data directory (generated)
└── results/                # Training results and plots
    ├── models/             # Saved model checkpoints
    └── plots/              # Visualization plots
```

### 🔧 Usage

#### 1. Prepare Data

```python
from data_loader import AzureVMDataLoader

loader = AzureVMDataLoader()
df = loader.generate_sample_data(n_vms=10, n_timestamps=5000)
data = loader.prepare_data(df, sequence_length=50)
```

#### 2. Train Models

```python
from train import ModelTrainer

trainer = ModelTrainer()
models, metrics = trainer.train_all_models(data, epochs=30)
```

#### 3. View Results

Results are automatically saved to `results/`:
- `results.json`: Performance metrics for all models
- `plots/training_history.png`: Training and validation curves
- `plots/predictions.png`: Prediction vs actual values
- `plots/metrics_comparison.png`: Model comparison

### 📈 Features

- ✅ Time series data preprocessing with sliding window approach
- ✅ Multiple state-of-the-art GRU architectures
- ✅ Comprehensive evaluation metrics (MSE, RMSE, MAE, R², MAPE)
- ✅ Automatic visualization of results
- ✅ Model checkpointing and early stopping
- ✅ Support for Azure Public Dataset

### 📊 Dataset

The models use the **Azure Public Dataset V1** which contains VM resource utilization traces:
- CPU utilization
- Memory utilization
- Network utilization

**Sample Data**: The code includes a sample data generator for quick testing. For production use, download the full Azure dataset from:
- [Azure Public Dataset](https://github.com/Azure/AzurePublicDataset)

---

## 🤖 Project 2: Connect Claude Code in Google Colab

Complete setup for connecting and using Claude (Anthropic's AI) in Google Colab notebooks.

### 🚀 Quick Start - Claude Integration

1. **Open the notebook in Google Colab:**
   - Upload `claude_colab_integration.ipynb` to Google Colab

2. **Get your Anthropic API Key:**
   - Visit [Anthropic Console](https://console.anthropic.com/)
   - Generate an API key

3. **Set up the API key in Colab:**
   - Go to Tools > Secrets in Google Colab
   - Add a new secret named `ANTHROPIC_API_KEY`

4. **Run the notebook!**

### 📁 Claude Integration Files

- **`claude_colab_integration.ipynb`**: Main notebook with examples
- **`claude_helper.py`**: Python helper utilities for Claude API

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
