# mobile-eval
Evaluate Trainning decisions on MobileNet

# Ajuste fino de MobileNetV2 para clasificación de sonidos ambientales (ESC-10)

Este trabajo estudia cómo cuatro decisiones de entrenamiento afectan el ajuste fino de una MobileNetV2 preentrenada sobre ESC-10, usando espectrogramas obtenidos con la STFT de PyTorch: el optimizador (SGD, SGD con momentum, Adam, AdamW, RMSprop), la estrategia de descongelado (`head_only`, `last_blocks`, `full`), la probabilidad de dropout y la activación de la cabeza (ReLU, LeakyReLU, GELU, SiLU, Tanh). Cada factor se varía por separado sobre los folds predefinidos, con varias semillas, seleccionando configuraciones en validación y evaluando en test con F1 macro, accuracy, AUC macro (ROC uno-contra-resto) y log-loss.

📄 **Paper:** [tomas-reisenman-paper.pdf](tomas-reisenman-paper.pdf)
