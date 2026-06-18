# Tesla Stock Price Prediction Using LSTM

## Project Overview

This project focuses on forecasting Tesla stock prices using a Long Short-Term Memory (LSTM) neural network. LSTM is a type of Recurrent Neural Network (RNN) designed to learn patterns from time-series data and make future predictions. The model is trained using historical Tesla stock price data and predicts future stock price movements based on previous trends.

---

## Dataset

* Dataset: Tesla Historical Stock Price Dataset
* Features Used: Open Stock Price
* Source: Historical Tesla stock market data (CSV file)

---

## Data Preprocessing

The following preprocessing steps were performed before training the model:

1. Loaded Tesla stock price dataset using Pandas.
2. Checked for missing values.
3. Selected the "Open" stock price feature.
4. Scaled the data using MinMaxScaler to normalize values between 0 and 1.
5. Created time-series sequences with a 60-day window.
6. Split the dataset into training and testing sets.

---

## LSTM Model Architecture

The model consists of:

* LSTM Layer (50 units, return_sequences=True)
* LSTM Layer (50 units)
* Dense Layer (25 units)
* Dense Output Layer (1 unit)

Model Compilation:

* Optimizer: Adam
* Loss Function: Mean Squared Error (MSE)

The model was trained on historical Tesla stock price data to learn stock market trends and patterns.

---

## Model Training

* Training Data: 75%
* Testing Data: 25%
* Epochs: As specified in the notebook
* Batch Size: As specified in the notebook
* Early Stopping was used to prevent overfitting.

---

## Evaluation Metrics

The model performance was evaluated using the following metrics:

* Mean Absolute Error (MAE): 28.38
* Mean Squared Error (MSE): 1257.55
* Root Mean Squared Error (RMSE): 35.46

These metrics indicate the average prediction error between actual and predicted Tesla stock prices.

---

## Results

The LSTM model successfully captured the overall trend of Tesla stock prices.

### Key Observations

* Predicted prices closely followed actual stock price movements.
* The model performed well on long-term trends.
* Minor deviations occurred during periods of high market volatility.

### Visualization

The project includes:

* Historical Stock Price Graph
* Actual vs Predicted Stock Price Comparison
* Evaluation Metrics Visualization

---

## Challenges Faced

* Stock market data is highly volatile.
* Limited features were used for prediction.
* Sudden market fluctuations affected prediction accuracy.

---

## Future Improvements

* Use additional features such as High, Low, Close, and Volume.
* Implement Bidirectional LSTM models.
* Perform Hyperparameter Tuning.
* Experiment with GRU and Transformer-based architectures.
* Deploy the model as a web application.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* TensorFlow / Keras
* Scikit-learn
* Jupyter Notebook

---

## How to Run the Project

1. Clone the repository:

```bash
git clone <repository_link>
```

2. Install required libraries:

```bash
pip install numpy pandas matplotlib seaborn tensorflow scikit-learn
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebook:

```bash
tesla_stock_price_prediction_with_lstm.ipynb
```

---

## Conclusion

This project demonstrates how Long Short-Term Memory (LSTM) networks can be used for stock price forecasting. The model achieved reasonable prediction accuracy and successfully learned patterns from historical Tesla stock market data. Further improvements can enhance forecasting performance and robustness.
