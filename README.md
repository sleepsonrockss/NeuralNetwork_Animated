# Manim Neural Network Animation Setup Guide

This repository contains code to animate neural networks using **Manim (Community Edition)**. Because Manim requires complex underlying system dependencies (like LaTeX for rendering mathematical symbols and FFmpeg for video compiling), this guide provides setup instructions for both local development and cloud-based rendering via Google Colab.

---

## Running in Google Colab (Recommended)

Running your animations in the cloud completely avoids system storage issues, ARM64 compatibility conflicts, and complex local environment tracking.

### Step-by-Step Instructions:
1. Open a fresh web browser tab and navigate to [colab.research.google.com](https://colab.research.google.com/).
2. Create a **New Notebook**.
3. In the first cell, copy and run the following system and library installation scripts:
   ```bash
   !sudo apt-get update
   !sudo apt-get install -y ffmpeg texlive texlive-latex-extra libcairo2-dev libpango1.0-dev
   !pip install manim
