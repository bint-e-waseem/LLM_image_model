# LLM_image_model


# Prompt-to-Image Generator using Stable Diffusion XL

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow.svg)
![Diffusers](https://img.shields.io/badge/Diffusers-Latest-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A powerful and easy-to-use text-to-image generation tool leveraging **Stable Diffusion XL (SDXL)** via Hugging Face's `diffusers` library. This notebook allows you to generate high-resolution, realistic images from text prompts with just a few lines of code, making it ideal for creative projects, concept visualisation, and AI art generation.

---

## ✨ Features

- **State-of-the-Art Model**: Utilizes `stabilityai/stable-diffusion-xl-base-1.0` for high-quality and detailed image generation.
- **Easy to Use**: Simple function-based interface to generate images from text prompts.
- **Customizable Parameters**: Adjustable parameters for fine-tuning the generation process, including:
    - `num_inference_steps`
    - `guidance_scale`
    - Image dimensions (`width`, `height`)
    - `seed` for reproducible results
- **Automatic Device Detection**: Works seamlessly on both CPU and GPU (CUDA) environments.
- **Hugging Face Integration**: Securely uses Hugging Face tokens for model authentication.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- A Hugging Face account with a valid access token.
- Google Colab or a local Jupyter environment.

### Installation

Clone this repository and install the required dependencies:

```bash
git clone https://github.com/your-username/prompt-to-image.git
cd prompt-to-image
pip install -r requirements.txt
```

**Or**, simply run the first cell of the notebook:

```python
!pip install -q -U diffusers transformers accelerate safetensors huggingface_hub
```

### Setting up the Hugging Face Token

Before running the notebook, you need to add your Hugging Face token:

#### Option 1: Using Google Colab Secrets (Recommended)

1.  Add your Hugging Face token to Colab's secrets with the name `HF_TOKEN`.
2.  Run the notebook. The code will automatically fetch the token.

#### Option 2: Direct Input

Alternatively, you can replace the `HF_TOKEN` variable directly in the code.

```python
# Replace 'your_hugging_face_token_here' with your actual token
HF_TOKEN = "your_hugging_face_token_here"
```

### Running the Notebook

1.  Open the `prompt_to_image.ipynb` notebook in Google Colab or your local Jupyter environment.
2.  Ensure you have set up your Hugging Face token as described above.
3.  Run all cells sequentially.
4.  In the final cell, you can modify the `prompt` variable to generate your own images.

```python
prompt = "A futuristic city at night, neon lights, flying cars, cinematic atmosphere, highly detailed, realistic, 4K, professional photography"

image = generate_image(prompt)
```

---

## 📝 Usage Guide

The core function in this notebook is `generate_image()`. Here is how you can use it with different parameters:

### Basic Usage

```python
# Generates an image based on the provided prompt
image = generate_image("A cat sitting on a spaceship")
```

### Customized Generation

```python
image = generate_image(
    prompt="A portrait of a cyberpunk samurai",
    negative_prompt="blurry, low quality, distorted",
    num_inference_steps=50,
    guidance_scale=7.0,
    width=768,
    height=512,
    seed=42
)
```

### Function Parameters Explained

| Parameter | Description | Default Value |
| :--- | :--- | :--- |
| `prompt` | The text description of the image you want to generate. | Required |
| `negative_prompt` | Describes what you do *not* want in the image. | `None` |
| `num_inference_steps` | The number of denoising steps. Higher values generally yield better quality but take longer. | `30` |
| `guidance_scale` | How closely the image should match the prompt. A higher value means closer adherence. | `7.5` |
| `width` | Width of the generated image. | `1024` |
| `height` | Height of the generated image. | `1024` |
| `seed` | A seed for reproducible results. | `None` |

---

## 💻 Tech Stack

This project is built using the following technologies:

- **[Hugging Face Diffusers](https://huggingface.co/docs/diffusers/index)**: The core library for state-of-the-art diffusion models.
- **[Transformers](https://huggingface.co/docs/transformers/index)**: For loading the text encoder and other transformer components.
- **[PyTorch](https://pytorch.org/)**: The deep learning framework used by the model.
- **Stable Diffusion XL (SDXL)**: The powerful base model (`stabilityai/stable-diffusion-xl-base-1.0`).

---

## 👥 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See the `LICENSE` file for more information.

---

## 🙏 Acknowledgements

- **Hugging Face** for providing the `diffusers` and `transformers` libraries.
- **Stability AI** for creating the incredible Stable Diffusion XL model.
- **The Open-Source Community** for their continuous support and development.

---

## 📧 Contact

Your Name - yashfawaseem 
yashfawaseem2006@gmail.com

Project Link: [https://github.com/your-username/prompt-to-image](https://github.com/your-username/prompt-to-image)
