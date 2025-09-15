# Vertex AI Fine-tuning Project

This repository contains notebooks and scripts for fine-tuning large language models (LLMs) using Google Cloud's Vertex AI platform. The project includes various approaches to model fine-tuning, deployment, and optimization.

## 📋 Project Structure

```
.
├── 01-build-custom-inference-images.ipynb    # Building custom inference containers
├── 02-upload-register-and-deploy-models.ipynb # Model deployment workflows
├── 03-from-hub-to-vertex-ai.ipynb           # Integration with Hugging Face Hub
├── 04-from-hub-to-vertex-ai-gpu.ipynb       # GPU-accelerated model deployment
├── 5.2_batching_and_dynamic_batching.ipynb  # Batch processing techniques
├── Fine-tunning Mixtral 8x7B.ipynb         # Mixtral model fine-tuning
├── Fine-tunning inivi-hire-V1.ipynb        # Custom model fine-tuning
├── Quantize_LLMs_to_GGUF (1).ipynb         # Model quantization
├── fine-tune-llama-2-for-sentiment-analysis (1).ipynb # LLaMA-2 sentiment analysis
├── fine-tune-llama-3-for-sentiment-analysis.ipynb # LLaMA-3 sentiment analysis
├── model_garden_pytorch_mixtral_deployment.ipynb # Model Garden integration
└── prompting-llama-3-like-a-pro.ipynb      # Advanced prompting techniques
```

## 🚀 Getting Started

### Prerequisites

- Google Cloud Platform account with Vertex AI enabled
- Google Cloud SDK installed and configured
- Python 3.8+
- Required Python packages (install via `pip install -r requirements.txt`)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd VertexAI_finetuning
   ```

2. Set up a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   pip install -r requirements.txt
   ```

3. Configure Google Cloud credentials:
   ```bash
   gcloud auth login
   gcloud config set project YOUR_PROJECT_ID
   ```

## 🧠 Available Notebooks

1. **Custom Inference Images**
   - Build and deploy custom inference containers for your models

2. **Model Deployment**
   - Upload, register, and deploy models to Vertex AI
   - Configure endpoints for model serving

3. **Hugging Face Integration**
   - Import models from Hugging Face Hub to Vertex AI
   - GPU-accelerated deployment options

4. **Fine-tuning**
   - Fine-tune LLaMA-2 and LLaMA-3 for sentiment analysis
   - Mixtral 8x7B fine-tuning
   - Custom model fine-tuning examples

5. **Optimization**
   - Model quantization with GGUF
   - Batch processing and dynamic batching
   - Advanced prompting techniques

## 📊 Usage

Each notebook is self-contained with detailed instructions. Start with the notebook that matches your use case and follow the step-by-step guide.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Google Cloud Vertex AI team
- Hugging Face for their amazing model hub
- Open-source community for valuable contributions
