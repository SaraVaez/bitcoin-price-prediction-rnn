# Bitcoin Price Prediction using Recurrent Neural Networks

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📊 Project Overview

This project implements **LSTM (Long Short-Term Memory)** and **GRU (Gated Recurrent Unit)** recurrent neural networks for predicting Bitcoin stock prices based on historical data. The model captures temporal dependencies and patterns in cryptocurrency price movements to forecast future trends.

### 🎯 Key Features

- ✅ **Multiple RNN Architectures**: Implementation of LSTM and GRU models
- ✅ **Time Series Analysis**: Proper train/test split maintaining temporal order
- ✅ **Data Preprocessing**: MinMax scaling and sequence generation for RNN input
- ✅ **Performance Metrics**: Comprehensive evaluation using MSE, RMSE, and visual analysis
- ✅ **Visualization**: Interactive plots showing predictions vs actual prices

## 🧠 Model Architecture

### LSTM Model
```
Input Layer → LSTM(50 units) → Dropout(0.2) → LSTM(50 units) → 
Dropout(0.2) → Dense(25) → Dense(1)
```

### GRU Model
```
Input Layer → GRU(50 units) → Dropout(0.2) → GRU(50 units) → 
Dropout(0.2) → Dense(25) → Dense(1)
```

## 📈 Dataset

- **Source**: Historical Bitcoin price data
- **Features**: Date, Open, High, Low, Close, Volume
- **Target**: Close price prediction
- **Train/Test Split**: Pre-2023 data for training, 2023+ for testing
- **Sequence Length**: 60 time steps for temporal dependency capture

## 🛠️ Technologies Used

- **Deep Learning**: TensorFlow, Keras
- **Data Processing**: NumPy, Pandas
- **Visualization**: Matplotlib
- **Preprocessing**: Scikit-learn (MinMaxScaler)

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
TensorFlow 2.x
Pandas
NumPy
Matplotlib
Scikit-learn
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/SaraVaez/bitcoin-price-prediction-rnn.git
cd bitcoin-price-prediction-rnn
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the Jupyter notebook:
```bash
jupyter notebook Bitcoin_Stock_Prediction_.ipynb
```

## 📊 Results

The model demonstrates strong predictive capabilities:

- **LSTM Performance**: Captures long-term dependencies effectively
- **GRU Performance**: Faster training with comparable accuracy
- **Visual Accuracy**: Close alignment between predicted and actual prices
- **Trend Detection**: Successfully identifies upward and downward market trends

### Sample Output

The model generates predictions that closely follow actual Bitcoin price movements, demonstrating the effectiveness of RNN architectures for time series forecasting.

## 💡 Key Insights

1. **Temporal Dependencies Matter**: RNNs excel at capturing sequential patterns in stock prices
2. **Data Normalization Critical**: MinMax scaling significantly improves model convergence
3. **Dropout Regularization**: Prevents overfitting in deep recurrent architectures
4. **Sequence Length**: 60-day lookback window provides optimal context

## 🔍 Model Evaluation

The project includes comprehensive evaluation metrics:

- **Mean Squared Error (MSE)**
- **Root Mean Squared Error (RMSE)**
- **Visual comparison plots**
- **Training vs validation loss curves**

## 🎓 Learning Outcomes

This project demonstrates:

- Time series data preprocessing and sequence generation
- Implementation of LSTM and GRU architectures
- Financial data analysis and forecasting techniques
- Proper train/test splitting for temporal data
- Model evaluation and performance visualization

## 🔮 Future Enhancements

- [ ] Add Bidirectional LSTM/GRU models
- [ ] Implement attention mechanisms
- [ ] Include additional technical indicators (RSI, MACD)
- [ ] Multi-step ahead forecasting
- [ ] Ensemble methods combining multiple architectures
- [ ] Real-time prediction API

## 📝 Code Structure

```
bitcoin-price-prediction-rnn/
│
├── Bitcoin_Stock_Prediction_.ipynb    # Main notebook
├── README.md                           # Project documentation
├── requirements.txt                    # Python dependencies
└── assets/                            # Visualizations and results
```

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Report bugs
- Suggest new features
- Improve documentation
- Submit pull requests

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Sara Vaez**

- GitHub: [@SaraVaez](https://github.com/SaraVaez)
- LinkedIn: [Sara Vaez](https://www.linkedin.com/in/saravaez)

## 🙏 Acknowledgments

- TensorFlow and Keras teams for excellent deep learning frameworks
- The cryptocurrency community for open data access
- Research papers on RNN architectures for time series forecasting

---

⭐ If you found this project helpful, please consider giving it a star!
