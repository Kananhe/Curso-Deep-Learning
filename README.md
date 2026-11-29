# Introduction to Deep Learning / Introducción al Deep Learning

**[English](#english) · [Español](#español)**

![Duration](https://img.shields.io/badge/duration-2h-blue)
![Level](https://img.shields.io/badge/level-introductory-green)
![Python](https://img.shields.io/badge/python-3.x-yellow)
![Keras](https://img.shields.io/badge/Keras%20%2F%20TensorFlow-orange)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-Transformers-ffcc00)

---

## English

### About the course

A 3-4-hour introductory course on **Deep Learning**, from the basics of artificial neural networks to Convolutional Neural Networks (CNN), Recurrent Neural Networks (RNN), the attention mechanism, and Transformers. It closes with practical criteria for deciding **when Deep Learning is (and is not) the right tool**.


### Instructor

**Dr. Elizabeth Cadenas Castrejón**
Postdoctoral researcher — Cinvestav, Irapuato Unit, Guanajuato, Mexico
📧 elizabeth.cadenas@cinvestav.mx

### Learning objectives

By the end of the course you will be able to:

- Explain what Deep Learning is and how it differs from classic Machine Learning.
- Describe how a neural network learns: forward propagation, loss, backpropagation, and gradient descent.
- Pick a suitable loss function, optimizer, and regularization technique.
- Understand the building blocks of a CNN and get to know the classic architectures (LeNet-5, AlexNet, VGG-16).
- Understand RNNs, LSTM, GRU, the attention mechanism, and the Transformer.
- Use pretrained models (transfer learning and LLMs).
- Decide when to use Deep Learning and when classic ML is a better choice.

### Course outline

| # | Module | Topics |
|---|--------|--------|
| 1 | **Introduction** | Artificial neural networks · What is Deep Learning · ML vs. DL · Data types (structured / unstructured) · Applications |
| 2 | **Deep Learning Fundamentals** | Artificial neuron · Activation functions · Forward propagation · Loss functions (MSE, BCE, CCE, SCCE) · Cost function · Backpropagation · Gradient descent & learning rate · Gradient descent variants (batch, SGD, mini-batch) · Optimizers (Momentum, RMSprop, Adagrad, Adam) · Epochs, batches, iterations · Train / validation / test splits · Overfitting: dropout, early stopping, data augmentation, batch normalization, L1/L2 regularization |
| 3 | **Convolutional Neural Networks (CNN)** | Convolution layer · Filters/kernels · Padding · Stride · Pooling · Fully connected layers · Classic architectures: LeNet-5, AlexNet, VGG-16 · Applications: classification, object detection, facial recognition, style transfer |
| 4 | **RNN and the attention mechanism** | Sequential data · Word representation (one-hot, embeddings) · RNN architectures · LSTM · GRU · The encoder–decoder bottleneck · Attention mechanism · Self-attention and the Transformer · LLMs (BERT, GPT) |
| 5 | **When to use Deep Learning?** | When to use it and when not · Decision criteria: data type, data size, features, compute, training time, interpretability |


### Hands-on notebooks

| Notebook | Goal | Concepts practiced |
|----------|------|--------------------|
| `01_mlp_mnist` | Train a multilayer perceptron (MLP) to classify handwritten digits from MNIST (28×28, 10 classes). Normalize → flatten (784 inputs) → dense ReLU layers → softmax; Adam + sparse categorical cross-entropy; plot loss/accuracy curves to detect overfitting. | Neuron, activation functions, loss, optimizers, epochs/batch |
| `01b_cnn_mnist_bn_dropout` | Classify MNIST again, this time with a Convolutional Neural Network instead of an MLP, and apply dropout and batch normalization to reduce overfitting and stabilize training. | Convolution, pooling, dropout, batch normalization, overfitting |
| `02_cnn_transfer_learning` | Build a CNN from scratch and compare it with transfer learning from a model pretrained on ImageNet (e.g., VGG16): data augmentation, freezing weights, custom classifier, optional fine-tuning. Compare accuracy and training time. | Convolution, filters, padding, stride, pooling, classic architectures |
| `02b_lstm_sentimientos` | Train an LSTM model to classify the sentiment of texts. | Word representation, embeddings, sequential data, LSTM, sentiment classification |
| `03_llm_transformers_huggingface` | Use pretrained Transformer models with Hugging Face Transformers: tokenization (words → tokens → IDs → embeddings), and `pipeline` tasks for sentiment analysis, text generation, and translation. | Word representation, embeddings, attention, Transformers |


### Prerequisites

- Basic Python (NumPy, Pandas, Matplotlib).
- Basic notions of linear algebra, calculus, and probability.
- A Google account to use [Google Colab](https://colab.research.google.com/). No local installation is needed.

### Getting started

The notebooks are designed to run in **Google Colab**, so you don't need to create an environment or install libraries on your computer.

1. Download the notebooks (`.ipynb`) from the course materials folder linked above.
2. Go to [Google Colab](https://colab.research.google.com/) and sign in with your Google account.
3. Select *File → Upload notebook* and choose the notebook you want to run.
4. Enable the GPU: *Runtime → Change runtime type → GPU* (recommended for the CNN, LSTM, and Transformer notebooks).
5. Run the cells in order (*Shift + Enter*).

### Roadmap to go deeper

1. **Foundations** — Python (NumPy, Pandas, Matplotlib); linear algebra, calculus, probability; *Mathematics for Machine Learning* (Deisenroth et al.).
2. **Machine Learning** — scikit-learn; *Machine Learning Specialization* (Andrew Ng, Coursera); practice on Kaggle.
3. **Deep Learning** — Keras/TensorFlow and PyTorch; *Deep Learning Specialization* (DeepLearning.AI); Chollet's *Deep Learning with Python*; Goodfellow et al.'s *Deep Learning*; fast.ai *Practical Deep Learning*.
4. **Specialization** — Vision (CNNs, object detection); NLP (Transformers and LLMs — [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)); [Dive into Deep Learning](https://d2l.ai/); read papers such as *Attention Is All You Need*.

---

## Español

### Acerca del curso

Curso introductorio de **3-4 horas** sobre **Deep Learning (aprendizaje profundo)**, desde los fundamentos de las redes neuronales artificiales hasta las Redes Neuronales Convolucionales (CNN), las Redes Neuronales Recurrentes (RNN), el mecanismo de atención y los Transformers. Cierra con criterios prácticos para decidir **cuándo conviene (y cuándo no) usar Deep Learning**.


### Instructora

**Dra. Elizabeth Cadenas Castrejón**
Investigadora posdoctoral — Cinvestav, Unidad Irapuato, Guanajuato, México
📧 elizabeth.cadenas@cinvestav.mx

### Objetivos de aprendizaje

Al terminar el curso podrás:

- Explicar qué es el Deep Learning y en qué se diferencia del Machine Learning clásico.
- Describir cómo aprende una red neuronal: propagación hacia adelante, pérdida, retropropagación y descenso del gradiente.
- Elegir una función de pérdida, un optimizador y una técnica de regularización adecuados.
- Comprender los componentes de una CNN y conocer las arquitecturas clásicas (LeNet-5, AlexNet, VGG-16).
- Comprender las RNN, LSTM, GRU, el mecanismo de atención y el Transformer.
- Usar modelos preentrenados (transfer learning y LLMs).
- Decidir cuándo usar Deep Learning y cuándo es mejor el ML clásico.

### Temario

| # | Módulo | Temas |
|---|--------|-------|
| 1 | **Introducción** | Redes neuronales artificiales · ¿Qué es Deep Learning? · ML vs. DL · Tipos de datos (estructurados / no estructurados) · Aplicaciones |
| 2 | **Fundamentos de Deep Learning** | Neurona artificial · Funciones de activación · Propagación hacia adelante · Funciones de pérdida (MSE, BCE, CCE, SCCE) · Función de costo · Retropropagación · Descenso del gradiente y tasa de aprendizaje · Variantes (batch, SGD, mini-batch) · Optimizadores (Momentum, RMSprop, Adagrad, Adam) · Épocas, batches, iteraciones · Conjuntos de entrenamiento / validación / prueba · Sobreajuste: dropout, early stopping, aumento de datos, batch normalization, regularización L1/L2 |
| 3 | **Redes Neuronales Convolucionales (CNN)** | Capa de convolución · Filtros/kernels · Padding · Stride · Pooling · Capas totalmente conectadas · Arquitecturas clásicas: LeNet-5, AlexNet, VGG-16 · Aplicaciones: clasificación, detección de objetos, reconocimiento facial, transferencia de estilo |
| 4 | **RNN y mecanismo de atención** | Datos secuenciales · Representación de palabras (one-hot, embeddings) · Arquitecturas RNN · LSTM · GRU · El cuello de botella encoder–decoder · Mecanismo de atención · Self-attention y el Transformer · LLMs (BERT, GPT) |
| 5 | **¿Cuándo usar Deep Learning?** | Cuándo usarlo y cuándo no · Criterios de decisión: tipo y cantidad de datos, características, cómputo, tiempo de entrenamiento, interpretabilidad |


### Notebooks prácticos

| Notebook | Objetivo | Conceptos practicados |
|----------|----------|-----------------------|
| `01_mlp_mnist` | Entrenar un perceptrón multicapa (MLP) para clasificar los dígitos manuscritos de MNIST (28×28, 10 clases). Normalizar → aplanar (784 entradas) → capas densas con ReLU → softmax; Adam + sparse categorical cross-entropy; graficar curvas de pérdida/precisión para detectar sobreajuste. | Neurona, funciones de activación, pérdida, optimizadores, épocas/batch |
| `01b_cnn_mnist_bn_dropout` | Clasificar de nuevo MNIST, ahora con una Red Neuronal Convolucional en lugar de una MLP, y aplicar dropout y batch normalization para reducir el sobreajuste y estabilizar el entrenamiento. | Convolución, pooling, dropout, batch normalization, sobreajuste |
| `02_cnn_transfer_learning` | Construir una CNN desde cero y compararla con transfer learning a partir de un modelo preentrenado en ImageNet (p. ej., VGG16): aumento de datos, congelar pesos, clasificador propio y fine-tuning opcional. Comparar precisión y tiempo de entrenamiento. | Convolución, filtros, padding, stride, pooling, arquitecturas clásicas |
| `02b_lstm_sentimientos` | Entrenar un modelo LSTM para clasificar sentimientos en textos. | Representación de palabras, embeddings, datos secuenciales, LSTM, clasificación de sentimientos |
| `03_llm_transformers_huggingface` | Usar modelos Transformer preentrenados con Hugging Face Transformers: tokenización (palabras → tokens → IDs → embeddings) y tareas con `pipeline`: análisis de sentimiento, generación de texto y traducción. | Representación de palabras, embeddings, atención, Transformers |


### Requisitos previos

- Python básico (NumPy, Pandas, Matplotlib).
- Nociones básicas de álgebra lineal, cálculo y probabilidad.
- Una cuenta de Google para usar [Google Colab](https://colab.research.google.com/). No se requiere instalar nada en tu computadora.

### Cómo empezar

Los notebooks están diseñados para ejecutarse en **Google Colab**, así que no necesitas crear un entorno ni instalar librerías en tu computadora.

1. Descarga los notebooks (`.ipynb`) de la carpeta de materiales del curso (enlace arriba).
2. Entra a [Google Colab](https://colab.research.google.com/) con tu cuenta de Google.
3. Selecciona *Archivo → Subir cuaderno* y elige el notebook que quieres ejecutar.
4. Activa la GPU: *Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU* (recomendado para los notebooks de CNN, LSTM y Transformers).
5. Ejecuta las celdas en orden (*Shift + Enter*).

### Ruta para profundizar

1. **Fundamentos** — Python (NumPy, Pandas, Matplotlib); álgebra lineal, cálculo y probabilidad; *Mathematics for Machine Learning* (Deisenroth et al.).
2. **Machine Learning** — scikit-learn; *Machine Learning Specialization* (Andrew Ng, Coursera); práctica en Kaggle.
3. **Deep Learning** — Keras/TensorFlow y PyTorch; *Deep Learning Specialization* (DeepLearning.AI); *Deep Learning with Python* (Chollet); *Deep Learning* (Goodfellow et al.); fast.ai *Practical Deep Learning*.
4. **Especialización** — Visión (CNN, detección de objetos); NLP (Transformers y LLMs — [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)); [Dive into Deep Learning](https://d2l.ai/); leer papers como *Attention Is All You Need*.

---

## References / Referencias

- Chollet, F. (2018). *Deep Learning with Python*. Manning.
- Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. https://www.deeplearningbook.org/
- LeCun, Y. et al. (1998). Gradient-based learning applied to document recognition. *Proc. IEEE*.
- Krizhevsky, A. et al. (2012). ImageNet classification with deep convolutional neural networks. *NeurIPS*.
- Simonyan, K. & Zisserman, A. (2015). Very deep convolutional networks for large-scale image recognition. *ICLR*.
- Rawat, W. & Wang, Z. (2017). Deep convolutional neural networks for image classification: a comprehensive review. *Neural Computation*.
- Bahdanau, D., Cho, K. & Bengio, Y. (2015). Neural machine translation by jointly learning to align and translate. *ICLR*.
- Vaswani, A. et al. (2017). Attention is all you need. *NeurIPS*.
- Zhang, A. et al. *Dive into Deep Learning*. https://d2l.ai/
- Hugging Face. *LLM Course*. https://huggingface.co/learn/llm-course

