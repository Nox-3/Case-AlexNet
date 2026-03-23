# Image Classification with AlexNet

## Overview
Implementation of the AlexNet architecture for image classification, adapted for the CIFAR-10 dataset. AlexNet was the winner of ImageNet 2012 and marked the beginning of the deep neural network era.

## 🚀 Features
- Implementation of the original AlexNet architecture
- Adaptation for CIFAR-10 (32x32 pixels)
- Data augmentation
- GPU support
- Metrics monitoring

## 📂 Project Structure
```
Case-AlexNet/
├── Case-AlexNet.ipynb  # Main notebook
├── README.md          # This file
└── data/              # Dataset folder
```

## 🛠️ Installation
```bash
pip install torch torchvision matplotlib
```

## 🚦 How to Use
1. Run the notebook:
   ```bash
   jupyter notebook Case-AlexNet.ipynb
   ```
2. Execute all cells sequentially
3. The dataset will be downloaded automatically

## 📊 Expected Results
- Test accuracy: ~80-82%
- Training time: ~20 minutes on GPU

## 🧠 Architecture
- 5 convolutional layers
- 3 fully connected layers
- ReLU activation
- Dropout for regularization
- Max pooling

## 📚 Additional Resources
- [Original Paper](https://papers.nips.cc/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)
- [PyTorch Documentation](https://pytorch.org/)

## 👨‍💻 Author

Project developed by Lucas for study and learning purposes.

## 📄 License

This project is for academic use for educational purposes.
