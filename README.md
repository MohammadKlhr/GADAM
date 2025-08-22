# 🧬 GADAM on MNIST

This repository contains an implementation of **GADAM (Genetic-Evolutionary Adam)**, a hybrid optimization algorithm that combines the strengths of **Adam** and **Genetic Algorithms** for training deep neural networks.  

The implementation is demonstrated on the **MNIST handwritten digit recognition task**, following the method proposed in the original paper:  

> Jiawei Zhang, Fisher B. Gouza. **“GADAM: Genetic-Evolutionary Adam for Deep Neural Network Optimization.”** arXiv:1805.07500, 2019. [Paper link](https://arxiv.org/abs/1805.07500)

---

## 🚀 Overview
- **Adam** converges quickly but can get stuck in local minima.  
- **Genetic Algorithms (GA)** are robust to local minima but slower to converge.  
- **GADAM** combines both:  
  - Each generation trains a population of models with Adam.  
  - Models are evolved via **crossover** and **mutation**.  
  - The fittest models are selected for the next generation.  

This allows GADAM to escape local minima and converge faster than Adam alone.

---

## 📂 Repository Structure
```
.
├── GADAM_MNIST_final.ipynb   # Jupyter notebook with the implementation
├── README.md                 # Project documentation
└── requirements.txt          # Dependencies (to be added)
```

---

## ⚙️ Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/your-username/GADAM-MNIST.git
cd GADAM-MNIST
pip install -r requirements.txt
```

---

## 📝 Usage
Run the notebook:
```bash
jupyter notebook GADAM_MNIST_final.ipynb
```

Inside the notebook, you can:
- Train MNIST with GADAM.  
- Compare results with **Adam, SGD, RMSProp, AdaGrad, and AdaDelta**.  
- Visualize training loss and accuracy across generations.  

---

## 📊 Results
According to the original paper and this implementation:
- **GADAM achieves higher accuracy and lower loss** on MNIST compared to Adam and other optimizers.  
- Reported test accuracy with **LeNet-5 on MNIST**:  
  - **GADAM:** 99.37%  
  - Adam: 99.18%  
  - RMSProp: 99.00%  
  - SGD: 94.51%  
  - AdaGrad: 95.96%  
  - AdaDelta: 66.08%  

*(You can insert your actual experimental plots and metrics here)*

---

## 📚 References
- Jiawei Zhang, Fisher B. Gouza. **“GADAM: Genetic-Evolutionary Adam for Deep Neural Network Optimization.”** arXiv:1805.07500, 2019. [PDF](https://arxiv.org/abs/1805.07500)  
- LeCun et al., **MNIST Dataset**: [http://yann.lecun.com/exdb/mnist/](http://yann.lecun.com/exdb/mnist/)

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome. Please open an issue or pull request!

---

## 📜 License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
