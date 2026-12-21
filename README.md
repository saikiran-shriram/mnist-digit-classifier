# MNIST Digit Classifier

A handwritten digit classification project built using **PyTorch** and the MNIST dataset.

The project uses a fully connected neural network to classify handwritten digits from 0 to 9.

## Model Architecture

The neural network consists of:

- **Input layer:** 784 features (28 × 28 image pixels)
- **Hidden layer:** 128 neurons
- **Activation:** ReLU
- **Output layer:** 10 neurons (digits 0–9)

## Dataset

- MNIST handwritten digit dataset
- 60,000 training images
- 10,000 testing images
- Image dimensions: 28 × 28 pixels
- Images normalized to tensor format using `ToTensor()`.

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Loss Function | CrossEntropyLoss |
| Optimizer | SGD |
| Learning Rate | 0.01 |
| Batch Size | 64 |
| Epochs | 5 |

## Results

**Test Accuracy: 91.28%**

The model was evaluated on the MNIST test dataset containing 10,000 images.

## Project Structure

```text
mnist-digit-classifier/
│
├── MNIST_Digit_Classifier.ipynb
├── mnist_model.pth
└── README.md
```

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Google Colab

## How to Run

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install torch torchvision numpy
```

3. Open `MNIST_Digit_Classifier.ipynb` in Google Colab or Jupyter Notebook.
4. Run the notebook cells to reproduce the training and evaluation.

## Model Weights

The trained model weights are saved in `mnist_model.pth` using PyTorch's `state_dict()`.

To load them, recreate the same model architecture before loading the weights.

---

**Author:** [saikiran-shriram](https://github.com/saikiran-shriram)
