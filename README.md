# Handwritten Digit Generation using GAN

## Project Overview

This project implements a **Generative Adversarial Network (GAN)** using TensorFlow and Keras to generate synthetic handwritten digit images.

The model is trained on the MNIST dataset, which contains grayscale images of handwritten digits (0–9). It consists of two neural networks, a Generator and a Discriminator, that compete with each other to improve the quality of generated images.

## Objectives

- Understand the working principle of Generative Adversarial Networks.
- Build and train Generator and Discriminator networks.
- Generate synthetic handwritten digit images.
- Evaluate GAN performance using loss values and accuracy metrics.
- Understand adversarial training and image generation.

## Model Architecture

The GAN consists of two components:

### 1. Generator

- Takes random noise of dimension 100 as input.
- Uses Dense and Reshape layers.
- Uses Conv2DTranspose layers for image generation.
- Generates 28 × 28 grayscale images.
- Uses Tanh activation in the output layer.

### 2. Discriminator

- Takes 28 × 28 grayscale images as input.
- Uses Conv2D and LeakyReLU layers.
- Uses Flatten and Dense layers.
- Classifies images as real or generated.

## Dataset

**MNIST Handwritten Digit Dataset**

- 60,000 training images.
- Image dimensions: 28 × 28 pixels.
- Grayscale images.
- Digit classes: 0–9.
- Pixel values normalized to the range [-1, 1].

The dataset is loaded directly using TensorFlow Keras.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab / Jupyter Notebook

## Implementation Workflow

1. Import the required libraries.
2. Load and preprocess the MNIST dataset.
3. Build the Generator network.
4. Build the Discriminator network.
5. Define adversarial loss functions and Adam optimizers.
6. Train both networks using GradientTape.
7. Generate synthetic handwritten digit images.
8. Evaluate the model using GAN metrics.

## Training Configuration

| Parameter | Value |
|---|---|
| Model | GAN |
| Dataset | MNIST |
| Epochs | 20 |
| Batch Size | 128 |
| Noise Dimension | 100 |
| Optimizer | Adam |
| Learning Rate | 0.0002 |
| Image Size | 28 × 28 |
| Output Channels | 1 |

## Evaluation Metrics

- **Generator Loss:** Measures how well the generator produces images that fool the discriminator.
- **Discriminator Loss:** Measures the discriminator's ability to distinguish real and generated images.
- **Real Image Accuracy:** Measures the percentage of real images classified correctly.
- **Fake Image Accuracy:** Measures the percentage of generated images classified correctly as fake.
- **Generated Image Diversity:** Uses standard deviation to measure variation in generated image pixel values.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/sadhusravya123/DL-WEEK9.git
   ```

2. Navigate to the project directory:

   ```bash
   cd DL-WEEK9
   ```

3. Install the required libraries:

   ```bash
   pip install tensorflow numpy matplotlib
   ```

4. Open the notebook:

   ```bash
   jupyter notebook DL_10.ipynb
   ```

5. Run all cells to train the GAN and generate synthetic handwritten digit images.

Alternatively, upload the notebook to Google Colab and execute all cells.

## Project Structure

```text
DL-WEEK9/
│
├── DL_10.ipynb
└── README.md
```

## Learning Outcomes

- Understanding Generative Adversarial Networks.
- Implementing deep learning architectures using TensorFlow.
- Understanding adversarial training.
- Generating synthetic images using neural networks.
- Evaluating generative models using performance metrics.

