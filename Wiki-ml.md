# Machine Learning Notes

> Comprehensive documentation of ML concepts, algorithms, and practical implementations

---

## 📋 Table of Contents

1. [[Fundamentals](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#fundamentals)](#fundamentals)
2. [[Supervised Learning](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#supervised-learning)](#supervised-learning)
3. [[Unsupervised Learning](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#unsupervised-learning)](#unsupervised-learning)
4. [[Deep Learning](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#deep-learning)](#deep-learning)
5. [[Model Optimization](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#optimization)](#optimization)
6. [[Practical Projects](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#projects)](#projects)
7. [[Resources](https://claude.ai/chat/c014715c-e0f3-4faa-b929-47a74186fb23#resources)](#resources)

---

## 🎯 Fundamentals

### Core Concepts

**What is Machine Learning?**
- Subset of AI focused on learning from data
- Systems improve through experience without explicit programming
- Three main types: Supervised, Unsupervised, Reinforcement

**Key Terminology**
```
Model: Mathematical representation of patterns in data
Features: Input variables used for prediction
Labels: Output/target variables (supervised learning)
Training: Process of learning from data
Inference: Making predictions on new data
```

### Mathematics Foundation

**Linear Algebra**
- Vectors and matrices
- Matrix operations
- Eigenvalues and eigenvectors
- [[See detailed notes →](https://claude.ai/chat/Math-for-ML#linear-algebra)](Math-for-ML#linear-algebra)

**Calculus**
- Gradients and derivatives
- Chain rule (critical for backpropagation)
- Optimization theory
- [[See detailed notes →](https://claude.ai/chat/Math-for-ML#calculus)](Math-for-ML#calculus)

**Probability & Statistics**
- Probability distributions
- Bayes theorem
- Statistical inference
- [[See detailed notes →](https://claude.ai/chat/Math-for-ML#statistics)](Math-for-ML#statistics)

---

## 🎓 Supervised Learning

### Linear Regression

**Concept**: Predict continuous values using linear relationship

**Formula**: 
```
y = mx + b
or in multivariable form:
y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ
```

**Implementation (Python)**
```python
import numpy as np
from sklearn.linear_model import LinearRegression

# Sample data
X = np.array([[1], [2], [3], [4], [5]])
y = np.array([2, 4, 5, 4, 5])

# Create and train model
model = LinearRegression()
model.fit(X, y)

# Make prediction
prediction = model.predict([[6]])
print(f"Prediction: {prediction}")
```

**When to use:**
- Linear relationship between features and target
- Simple, interpretable model needed
- Baseline model for comparison

**Limitations:**
- Assumes linear relationship
- Sensitive to outliers
- May underfit complex data

---

### Logistic Regression

**Concept**: Binary classification using sigmoid function

**Sigmoid Function**:
```
σ(z) = 1 / (1 + e^(-z))
```

**Key Points**:
- Output between 0 and 1 (probability)
- Decision boundary at 0.5
- Maximum likelihood estimation for training

**Implementation**:
```python
from sklearn.linear_model import LogisticRegression

# Binary classification
model = LogisticRegression()
model.fit(X_train, y_train)

# Get probabilities
probabilities = model.predict_proba(X_test)
```

---

### Decision Trees

**Concept**: Tree-like model of decisions and consequences

**How it works**:
1. Start with entire dataset
2. Find best feature to split on
3. Recursively split until stopping criteria
4. Each leaf represents a prediction

**Splitting Criteria**:
- **Gini Impurity**: Measures how often randomly chosen element would be incorrectly classified
- **Entropy**: Measures randomness/uncertainty in data
- **Information Gain**: Reduction in entropy after split

**Advantages**:
- Easy to interpret and visualize
- Handles both numerical and categorical data
- No need for feature scaling

**Disadvantages**:
- Prone to overfitting
- Unstable (small data changes cause different trees)
- Biased toward features with more levels

---

## 🔍 Unsupervised Learning

### K-Means Clustering

**Concept**: Partition data into K clusters based on similarity

**Algorithm**:
```
1. Initialize K cluster centroids randomly
2. Assign each point to nearest centroid
3. Recalculate centroids as mean of assigned points
4. Repeat steps 2-3 until convergence
```

**Implementation**:
```python
from sklearn.cluster import KMeans

# Create and fit model
kmeans = KMeans(n_clusters=3, random_state=42)
clusters = kmeans.fit_predict(X)

# Get cluster centers
centers = kmeans.cluster_centers_
```

**Choosing K**:
- Elbow method (plot inertia vs K)
- Silhouette score
- Domain knowledge

---

## 🧠 Deep Learning

### Neural Networks Basics

**Architecture**:
```
Input Layer → Hidden Layer(s) → Output Layer
```

**Key Components**:
1. **Neurons**: Basic units performing weighted sum + activation
2. **Weights**: Learned parameters
3. **Activation Functions**: Introduce non-linearity
4. **Loss Function**: Measures prediction error
5. **Optimizer**: Updates weights (e.g., SGD, Adam)

**Common Activation Functions**:
- ReLU: `f(x) = max(0, x)`
- Sigmoid: `f(x) = 1/(1+e^(-x))`
- Tanh: `f(x) = (e^x - e^(-x))/(e^x + e^(-x))`

---

### Backpropagation

**Concept**: Algorithm to calculate gradients for weight updates

**Steps**:
1. Forward pass: Calculate predictions
2. Calculate loss
3. Backward pass: Compute gradients using chain rule
4. Update weights using gradient descent

**Gradient Descent Update**:
```
w_new = w_old - α * ∂L/∂w
where α is learning rate
```

---

## ⚡ Optimization Techniques {#optimization}

### Gradient Descent Variants

**Batch Gradient Descent**
- Uses entire dataset for each update
- Slow but stable
- Guaranteed convergence (convex functions)

**Stochastic Gradient Descent (SGD)**
- Uses single sample per update
- Fast but noisy
- May escape local minima

**Mini-batch Gradient Descent**
- Uses small batch of samples
- Balance between speed and stability
- Most commonly used in practice

### Advanced Optimizers

**Adam (Adaptive Moment Estimation)**
```python
from tensorflow.keras.optimizers import Adam

optimizer = Adam(learning_rate=0.001)
```
- Combines momentum and RMSprop
- Adaptive learning rates per parameter
- Usually good default choice

**Learning Rate Scheduling**
- Step decay: Reduce LR at fixed intervals
- Exponential decay: Continuous reduction
- Cosine annealing: Cyclical reduction

---

## 💻 Practical Projects {#projects}

### Project 1: Image Classification (MNIST)

**Objective**: Classify handwritten digits (0-9)

**Approach**:
```python
import tensorflow as tf
from tensorflow.keras import layers, models

# Load data
(X_train, y_train), (X_test, y_test) = tf.keras.datasets.mnist.load_data()

# Normalize
X_train = X_train / 255.0
X_test = X_test / 255.0

# Build model
model = models.Sequential([
    layers.Flatten(input_shape=(28, 28)),
    layers.Dense(128, activation='relu'),
    layers.Dropout(0.2),
    layers.Dense(10, activation='softmax')
])

# Compile
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Train
model.fit(X_train, y_train, epochs=5, validation_split=0.2)

# Evaluate
test_loss, test_acc = model.evaluate(X_test, y_test)
print(f'Test accuracy: {test_acc}')
```

**Results**: ~98% accuracy achievable

**Key Learnings**:
- Importance of normalization
- Dropout for regularization
- Validation split for monitoring

---

### Project 2: Sentiment Analysis

**Objective**: Classify movie reviews as positive/negative

**Dataset**: IMDB movie reviews

**Approach**: LSTM-based text classification

[[See full implementation →](https://claude.ai/chat/Projects/Sentiment-Analysis)](Projects/Sentiment-Analysis)

---

## 📚 Resources {#resources}

### Books
- **"Deep Learning" by Goodfellow, Bengio, Courville**
  - Comprehensive theoretical foundation
  - Available free online
  
- **"Hands-On Machine Learning" by Aurélien Géron**
  - Practical, code-focused
  - Great for beginners

### Courses
- Andrew Ng's Machine Learning (Coursera)
- Fast.ai Practical Deep Learning
- Stanford CS229

### Papers
- [[Attention is All You Need](https://arxiv.org/abs/1706.03762)](https://arxiv.org/abs/1706.03762) (Transformers)
- [[ImageNet Classification with Deep CNNs](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks) (AlexNet)
- [[Batch Normalization](https://arxiv.org/abs/1502.03167)](https://arxiv.org/abs/1502.03167)

### Tools & Frameworks
- **TensorFlow**: Production-grade, Google
- **PyTorch**: Research-friendly, Facebook
- **Scikit-learn**: Traditional ML
- **Keras**: High-level API (part of TensorFlow)

---

## 🔗 Related Pages

- [[Math for Machine Learning](https://claude.ai/chat/Math-for-ML)](Math-for-ML)
- [[Data Preprocessing](https://claude.ai/chat/Data-Preprocessing)](Data-Preprocessing)
- [[Model Evaluation Metrics](https://claude.ai/chat/Model-Evaluation)](Model-Evaluation)
- [[Project Portfolio](https://claude.ai/chat/Projects)](Projects)
- [[Paper Reviews](https://claude.ai/chat/Paper-Reviews)](Paper-Reviews)

---

## 📝 Notes & Updates

**February 2026**
- Added optimization techniques section
- Updated practical projects
- Reviewed and revised fundamentals

**January 2026**
- Initial page creation
- Added supervised learning algorithms
- Started deep learning section

---

*This is a living document. Last updated: February 10, 2026*