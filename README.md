🧠 MNIST Digit Classifier – Neural Network from Scratch (NumPy)

A fully connected neural network implemented from scratch using NumPy to classify handwritten digits (0–9) from the MNIST dataset.

This project demonstrates a complete deep learning pipeline including:

Data preprocessing

Forward propagation

Backpropagation

Gradient descent optimization

Prediction & visualization

No deep learning frameworks (TensorFlow, PyTorch, etc.) were used.

📌 Features

Two-layer neural network (1 hidden layer)

ReLU activation

Softmax output layer

Cross-entropy loss (via softmax derivative simplification)

Manual backpropagation

Gradient descent training

Accuracy tracking during training

Image visualization for predictions

🏗 Model Architecture
Input Layer      → 784 neurons (28×28 pixels)
Hidden Layer     → 10 neurons (ReLU)
Output Layer     → 10 neurons (Softmax)
Forward Propagation

Z1 = W1·X + b1

A1 = ReLU(Z1)

Z2 = W2·A1 + b2

A2 = Softmax(Z2)

📂 Dataset

CSV format (train.csv)

First column: Label (0–9)

Remaining 784 columns: Pixel values (flattened 28×28 image)

Pixel values are normalized:

X = X / 255

Dataset split:

1,000 samples → Development set

Remaining samples → Training set

⚙️ Training Configuration
Parameter	Value
Learning Rate	0.10
Iterations	1000
Hidden Neurons	10
Optimization	Gradient Descent
Training Accuracy Progress
Iteration	Accuracy
0	~12%
100	~64%
500	~84%
1000	~88%

Final Training Accuracy: ~88%

🧮 Mathematical Components
ReLU
ReLU(z) = max(0, z)
Softmax (Numerically Stable)
Softmax(z) = exp(z - max(z)) / Σ exp(z - max(z))
One-Hot Encoding

Used to convert labels into vector form for loss computation.

🚀 How to Run
1️⃣ Install Dependencies
pip install numpy pandas matplotlib
2️⃣ Place Dataset

Update the dataset path in the notebook:

data = pd.read_csv("path_to_train.csv")
3️⃣ Train the Model
w1, b1, w2, b2 = gradient_descent(x_train, y_train, 0.10, 1000)
4️⃣ Test Prediction
test_prediction(index, w1, b1, w2, b2)

This will:

Print prediction

Print actual label

Display the digit image

📊 Example Output
Prediction: [5]
Label: 5
📁 Project Structure
├── train.csv
├── neural_network.ipynb
└── README.md
🎯 Learning Objectives

This project demonstrates:

Matrix-based neural network implementation

Manual gradient derivation

Backpropagation from scratch

Softmax numerical stabilization

One-hot encoding

Full training loop implementation

🔮 Possible Improvements

Add validation accuracy tracking

Implement mini-batch gradient descent

Add cost function visualization

Add model saving/loading

Increase hidden layer size

Add multiple hidden layers

Implement regularization (L2 / Dropout)

📌 Why This Project Matters

This project builds a neural network entirely using NumPy, helping understand:

What deep learning frameworks do internally

How gradients flow through a network

How optimization works mathematically

It is ideal for students learning machine learning fundamentals.

👨‍💻 Author

Built for educational purposes to deeply understand neural network mechanics without external ML libraries
