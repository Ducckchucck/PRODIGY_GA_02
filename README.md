# PRODIGY_GA_02: Image Generation with Pre-trained Models

## Overview
This repository contains the implementation for **Task 02** of the Prodigy Infotech Generative AI Internship.
The goal of this task is to utilize pre-trained generative models like Stable Diffusion to create images from text prompts.

## Theoretical Background

### Diffusion Models
Diffusion models are a class of latent variable models trained to generate data by reversing a forward diffusion process. 
The forward process gradually adds Gaussian noise to the data until it becomes pure random noise. The model is trained to learn the reverse process: starting from random noise and gradually denoising it to recover the original data.

### Stable Diffusion
**Stable Diffusion** is a specific, highly efficient type of diffusion model known as a *Latent Diffusion Model* (LDM). Instead of operating in the high-dimensional pixel space (which is computationally expensive), it operates in a lower-dimensional *latent space* compressed by an Autoencoder.

Key Components of Stable Diffusion:
1. **Variational Autoencoder (VAE):** Compresses images into a smaller latent space and decodes latent representations back into images.
2. **U-Net:** The core neural network that performs the denoising step in the latent space. It is conditioned on text embeddings.
3. **Text Encoder (CLIP):** Transforms the text prompt into embeddings that the U-Net uses to guide the denoising process towards the requested image.

By providing a text prompt, the CLIP model generates embeddings that guide the U-Net to denoise a random latent tensor into a structured representation, which the VAE finally decodes into the final image.

## Setup Instructions

1. Clone the repository (if not already done).
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter Notebook `task2_image_generation.ipynb` in your preferred environment (e.g., VS Code, JupyterLab, Google Colab) to view the implementation and theory together.

## Execution
Run the cells sequentially in the Jupyter Notebook to:
1. Load the `StableDiffusionPipeline` from the Hugging Face `diffusers` library.
2. Define a text prompt.
3. Generate and visualize the resulting image.
