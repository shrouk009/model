# Text Classification Using DistilBERT

## Project Overview
This project demonstrates how transfer learning can be used to classify news articles using a pre-trained DistilBERT model. The goal is to improve text classification accuracy while reducing training time and computational cost.

## Dataset
The AG News dataset contains four categories:
- World
- Sports
- Business
- Science and Technology

A subset of 2,000 training samples and 500 testing samples was used.

## Model and Training
- Model: DistilBERT (distilbert-base-uncased)
- Framework: Hugging Face Transformers
- Epochs: 2
- Learning Rate: 2e-5
- Batch Size: 16
- Weight Decay: 0.01
- Maximum Sequence Length: 256 tokens

## Results

| Metric | Before Fine-tuning | After Fine-tuning |
|--------|-------------------|------------------|
| Accuracy | 26.2% | 87.2% |
| Loss | 1.3851 | 0.4010 |

## Conclusion
Fine-tuning significantly improved the model's accuracy from 26.2% to 87.2% in only two epochs. These results demonstrate the effectiveness of transfer learning for text classification, even with a relatively small training dataset.

## Requirements
- Python
- Transformers
- Datasets
- Accelerate
- PyTorch
- NumPy
