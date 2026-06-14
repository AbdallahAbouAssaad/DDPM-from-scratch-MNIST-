# DDPM-from-scratch-MNIST-
Minimal Diffusion Model Implementation in PyTorch

This project implements a minimal Denoising Diffusion Probabilistic Model (DDPM) from scratch using PyTorch, trained on MNIST without relying on high-level diffusion libraries.

The goal is educational: to clearly expose the forward diffusion process, noise schedule design, neural noise prediction model, and reverse sampling procedure.

Key components implemented manually:
- Linear beta noise schedule
- Closed-form forward diffusion process
- Sinusoidal timestep embeddings
- Simple CNN-based noise predictor
- DDPM sampling loop from pure noise to image generation

This implementation avoids abstraction layers to emphasize the underlying mathematics and mechanics of diffusion models.
