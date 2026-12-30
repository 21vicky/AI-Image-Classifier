🤖 AI Image Classifier

An AI-powered image classification application built using Python, Hugging Face Transformers, Vision Transformer (ViT), and Gradio.

Upload an image and let a pretrained deep learning model recognize its contents, returning the Top 3 predictions with confidence scores through an interactive web interface.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Model-Vision%20Transformer-orange" />
  <img src="https://img.shields.io/badge/Hugging%20Face-Transformers-yellow?logo=huggingface" />
  <img src="https://img.shields.io/badge/Interface-Gradio-ff7c00" />
  <img src="https://img.shields.io/badge/Framework-PyTorch-ee4c2c?logo=pytorch" />
</p>---

🚀 Live Demo

Try the AI Image Classifier directly in your browser!

<p align="center">
  <a href="https://f4150376aa946d6f95.gradio.live/">
    <img src="https://img.shields.io/badge/🚀_Launch_AI_Image_Classifier-Live_Demo-orange?style=for-the-badge" />
  </a>
</p>«⚠️ Note: The Gradio public URL is temporary. The demo works only while the associated runtime and sharing session remain active.»

✨ Features

- 📤 Upload images in JPG, JPEG, and PNG formats.
- 🧠 AI-powered image recognition.
- 🏆 Displays the Top 3 predicted categories.
- 📊 Confidence scores for each prediction.
- ⚡ Pretrained Vision Transformer architecture.
- 🌐 Interactive and user-friendly Gradio interface.
- ☁️ Developed and tested using Google Colab.

🛠️ Tech Stack

Technology| Purpose
Python| Core programming language
Hugging Face Transformers| Pretrained AI model
Vision Transformer (ViT)| Image classification
PyTorch| Deep learning framework
Gradio| Interactive web interface
Pillow| Image processing
Google Colab| Development environment

🧠 AI Model

Model: "google/vit-base-patch16-224"

Architecture: Vision Transformer (ViT)

Training Dataset: ImageNet-1k

Classification Categories: 1,000

The application uses a pretrained Vision Transformer model that processes images and predicts their most likely categories based on learned visual patterns.

🔗 "Explore the pretrained model on Hugging Face" (https://huggingface.co/google/vit-base-patch16-224)

⚙️ Installation

Install the required Python libraries:

pip install transformers torch pillow gradio

▶️ How to Run

1. Open the "AI_Image_Classifier.ipynb" notebook in Google Colab.
2. Install the required dependencies.
3. Load the pretrained Vision Transformer model.
4. Initialize the Gradio interface.
5. Run the application.
6. Upload an image and explore the Top 3 predictions.

📂 Project Structure

AI-Image-Classifier/
│
├── AI_Image_Classifier.ipynb
├── README.md
├── LICENSE
└── .gitignore

🔍 How It Works

       Upload Image
            |
            ▼
      Image Processing
            |
            ▼
    Vision Transformer
       (ViT Model)
            |
            ▼
    Image Classification
            |
            ▼
     Top 3 Predictions
            |
            ▼
   Confidence Scores
            |
            ▼
      Gradio Interface

🎯 Project Objective

The primary objective of this project is to explore the fundamentals of computer vision and deep learning by integrating a pretrained Vision Transformer model into an interactive image classification application.

It demonstrates how modern transformer-based AI models can be used to build practical machine learning applications without training a model from scratch.

👨‍💻 Author

Vignesh U

Full Stack Developer | Python | AI & Data Analytics

- GitHub: "@21vicky" (https://github.com/21vicky)
- LinkedIn: "Vignesh U" (https://www.linkedin.com/in/vignesh1121/)

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
  <br/>
  <b>Built with Python, AI & curiosity. 🤖</b>
</p>