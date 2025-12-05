# **LSTM Economic Time Series Forecaster**

## **Overview**

In this project, I implemented a Long Short-Term Memory (LSTM) neural network to forecast economic cycles. Time series forecasting is a crucial part of econometrics, used for predicting GDP growth, stock prices, or inflation rates.

I created this script to demonstrate how deep learning handles sequential data better than traditional linear regressions by retaining "memory" of past events.

## **What is an LSTM?**

Standard Recurrent Neural Networks (RNNs) suffer from a problem called the "vanishing gradient," which means they tend to forget early data points in a long sequence. In an economic context, this is bad because a market shock 12 months ago might still be influencing today's prices.

To solve this, I used an LSTM (Long Short-Term Memory) network.

### **How it works (My Interpretation)**

Think of an LSTM as an economist reading a news feed. It doesn't just read the current headline; it has a mental state (memory). As it processes data, it uses three specific "gates" to manage information:

**Forget Gate**: Decides what information is no longer relevant (e.g., "The volatility from the 2008 crash is no longer driving daily variance, let's forget that specific noise").

**Input Gate**: Decides what new information is important to store (e.g., "This new inflation report is critical, let's update our internal state").

**Output Gate**: Decides what the prediction should be based on the current input and the filtered internal memory.

## **The Code Structure**

### **1. Data Generation**

Since I wanted this repository to be standalone, I wrote a generate_economic_data function. It creates a synthetic dataset that mimics real-world economic indicators by combining:

**Trend**: Long-term growth.

**Cycle**: A sine wave representing business cycles (boom/bust).

**Noise**: Random market volatility.

### **2. Preprocessing**

Neural networks converge faster when data is small. I used MinMaxScaler to compress the economic index between 0 and 1. I also reshaped the data into a 3D array [samples, time_steps, features], which is the required input format for Keras LSTMs.

### 3. **The Model**

I utilized the Keras library to build the network:

model = Sequential()
model.add(LSTM(50, input_shape=(1, look_back)))
model.add(Dense(1))


I set a look_back of 12, meaning the model looks at the previous 12 time steps (e.g., a year) to predict the next step.

### 4. **Results**

The script concludes by plotting the Actual vs. Predicted values using Matplotlib, allowing for a visual assessment of how well the model captured the cyclical nature of the data.
