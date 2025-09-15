# Vertex AI Fine-tuning Project

This repository contains a collection of Jupyter notebooks and scripts for fine-tuning and deploying large language models (LLMs) using Google Cloud's Vertex AI platform. The project covers various aspects of model fine-tuning, deployment, and optimization techniques.

## 🚀 Features

- **Custom Model Fine-tuning**: Notebooks for fine-tuning various LLM architectures
- **Vertex AI Integration**: Seamless deployment to Google Cloud's Vertex AI
- **Model Optimization**: Techniques including quantization and batching
- **Hugging Face Integration**: Easy import and deployment of models from Hugging Face Hub
- **GPU Acceleration**: Optimized for GPU-accelerated training and inference

## 📂 Project Structure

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
├── prompting-llama-3-like-a-pro.ipynb      # Advanced prompting techniques
└── ray_batch_job.py                       # Batch processing script
```

## 🛠️ Setup

### Prerequisites

- Google Cloud Platform account with Vertex AI enabled
- Google Cloud SDK installed and configured
- Python 3.8+
- Jupyter Lab/Notebook

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ayush1330/-VertexAI_finetuning.git
   cd VertexAI_finetuning
   ```

2. Set up a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure Google Cloud:
   ```bash
   gcloud auth login
   gcloud config set project YOUR_PROJECT_ID
   gcloud auth application-default login
   ```

## 🧠 Notebooks Overview

1. **Fine-tuning Notebooks**
   - `fine-tune-llama-2-for-sentiment-analysis.ipynb`: Fine-tune LLaMA-2 for sentiment analysis
   - `fine-tune-llama-3-for-sentiment-analysis.ipynb`: Fine-tune LLaMA-3 for sentiment analysis
   - `Fine-tunning Mixtral 8x7B.ipynb`: Fine-tune Mixtral 8x7B model
   - `Fine-tunning inivi-hire-V1.ipynb`: Custom model fine-tuning

2. **Deployment & Optimization**
   - `01-build-custom-inference-images.ipynb`: Create custom inference containers
   - `02-upload-register-and-deploy-models.ipynb`: Deploy models to Vertex AI
   - `5.2_batching_and_dynamic_batching.ipynb`: Implement batch processing
   - `Quantize_LLMs_to_GGUF.ipynb`: Model quantization techniques

3. **Integration**
   - `03-from-hub-to-vertex-ai.ipynb`: Import models from Hugging Face Hub
   - `04-from-hub-to-vertex-ai-gpu.ipynb`: GPU-accelerated deployment
   - `model_garden_pytorch_mixtral_deployment.ipynb`: Model Garden integration

## 📊 Usage

1. Open any notebook in Jupyter Lab/Notebook
2. Follow the step-by-step instructions in the notebook
3. Ensure you have the necessary permissions and quotas in your GCP project
4. Update the configuration parameters as needed for your use case

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Google Cloud Vertex AI team
- Hugging Face for their amazing model hub
- Open-source community for valuable contributions