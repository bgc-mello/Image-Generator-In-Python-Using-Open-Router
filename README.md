# 🎨 Python AI Image Generator

An open-source Python application that harnesses generative artificial intelligence to transform text descriptions into high-quality visual art. Whether configured to run locally via state-of-the-art diffusion weights or connected directly to cloud-based inference APIs, this project provides a unified, developer-friendly interface for prompt engineering and rapid image prototyping.

## 🚀 Features

*   **Text-to-Image Generation:** Generate vibrant images across multiple artistic styles from simple text prompts.
*   **Batch Processing:** Queue up multiple prompts or iterate through an array of randomized seeds to find the perfect generation.
*   **Advanced Parameter Control:** Fine-tune generations by specifying negative prompts, adjustment scales (CFG), inference step counts, and explicit aspect ratios.
*   **Local or Cloud Support:** Easily switch between a lightweight API client configuration or a heavy-duty local pipeline.
*   **Auto-Saving & Metadata:** Automatically saves output images alongside a structured JSON file detailing the exact prompt configurations used.

## 🛠️ Tech Stack

*   **Language:** Python 3.10+
*   **Core AI Libraries:** PyTorch, `diffusers`, `transformers` (or `openai` for cloud-based pipelines)
*   **Image Handling:** Pillow (PIL)
*   **UI Dashboard (Optional):** Gradio / Streamlit

## 📦 Installation

1. **Clone the repository:**
```bash
   git clone [https://github.com/yourusername/ai-image-generator.git](https://github.com/yourusername/ai-image-generator.git)
   cd ai-image-generator
