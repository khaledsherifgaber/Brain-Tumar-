# 🧠 Brain Tumor MRI AI Assistant

An advanced, AI-powered web application designed to analyze Brain MRI scans, classify tumors using PyTorch Convolutional Neural Networks, and provide interactive clinical explanations via a specialized Groq-powered LLM assistant.

## ✨ Features
- **🖼️ MRI Image Analysis** – Upload `.jpg`, `.jpeg` or `.png` scans for instant processing.
- **🔬 Tumor Classification** – Uses a custom PyTorch model to detect 4 classes: Glioma, Meningioma, Pituitary, or No Tumor.
- **📊 Confidence Visualizer** – Provides detailed probability bars for primary and secondary detections.
- **💬 Clinical LLM Chat** – An integrated clinical assistant powered by Groq (Llama 3) that understands the MRI context and answers related diagnosis questions.
- **⚡ Performance Optimized** – Features dedicated prediction workers and cached model weights for faster throughput.


