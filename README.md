# 📈 Stock Market Prediction using GRU & LSTM (PyTorch)

## 📌 Objective
This project implements a multi-output time series forecasting model using GRU and LSTM to predict the next 5 days of stock market features based on the previous 10 days of data.

---

## 📊 Dataset Features
The dataset contains the following 11 features:
- Prev Close  
- Open  
- High  
- Low  
- Last  
- Close  
- VWAP  
- Volume  
- Turnover  
- Trades  
- Deliverable Volume / % Deliverable  

---

## ⚙️ Machine Learning Pipeline

1. **Data Cleaning**
   - Removed missing (NaN) values
   - Removed duplicate entries
   - Ensured correct numeric format

2. **Normalization**
   - Applied MinMaxScaler to scale features between 0 and 1

3. **Sequence Generation**
   - Input: Last 10 days of all 11 features
   - Output: Next 5 days of all 11 features

4. **Train-Test Split**
   - 80% training data
   - 20% testing data

---

## 🧠 Models Used

### 🔹 GRU (Gated Recurrent Unit)
- Handles temporal dependencies efficiently
- Faster training compared to LSTM

### 🔹 LSTM (Long Short-Term Memory)
- Captures long-term dependencies
- More complex memory mechanism

---

## 🏗️ Model Architecture

- Input Shape: `(batch, 10, 11)`
- GRU/LSTM Layers: 2 layers with hidden size 64
- Fully Connected Layer: Outputs `(5 × 11)` values
- Output Shape: `(batch, 5, 11)`

---

## 📈 Evaluation Metrics

The model performance is evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

---

## 📊 Visualization

- Plotted predicted vs actual values
- Used proper time-sequence plotting (no flattening distortion)
- Visualized predictions for multiple forecast horizons

---
