# Stock Price Prediction with RNN & LSTM

This project demonstrates how to predict Google stock prices using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM) models. It is part of an AI assignment to explore time-series forecasting with Deep Learning.

## 📂 Project Structure

- **`Lab_5_Completed.ipynb`**: The main Jupyter Notebook containing the data preprocessing, model building (RNN & LSTM), training, and visualization code.
- **`Google_Stock_Price_Train.csv`**: Historical stock price data used for training the models (2012-2016).
- **`Google_Stock_Price_Test.csv`**: Stock price data used for testing the models (Jan 2017).

## 🚀 Key Features

*   **Data Preprocessing**: Scaling of stock prices and creation of a time-series dataset with 50 timesteps.
*   **RNN Model**: A stacked SimpleRNN architecture with Dropout regularization.
*   **LSTM Model**: A stacked LSTM architecture with Dropout regularization to capture long-term dependencies.
*   **Visualization**: Comparative plots showing Real vs. RNN Predicted vs. LSTM Predicted stock prices.

## 🛠️ How to Run

### Option 1: Running Locally

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd <your-repo-name>
    ```

2.  **Install technical dependencies:**
    Ensure you have Python installed along with the following libraries:
    ```bash
    pip install numpy pandas matplotlib tensorflow scikit-learn jupyter
    ```

3.  **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```

4.  **Open `Lab_5_Completed.ipynb`** and run all cells.

### Option 2: Running on Google Colab ☁️

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Click **File > Upload notebook** and select `Lab_5_Completed.ipynb`.
3.  **Upload Datasets:**
    *   Click the folder icon (Files) on the left sidebar.
    *   Upload `Google_Stock_Price_Train.csv` and `Google_Stock_Price_Test.csv`.
    *   *Note:* You must upload these files every time the runtime connects, as Colab storage is temporary.
4.  **Enable GPU (Optional but Recommended):**
    *   Go to **Runtime > Change runtime type**.
    *   Select **T4 GPU** for faster training.
5.  **Run All Cells:** Click **Runtime > Run all**.

## 📊 Results

The notebook produces a visualization comparing the actual stock prices for January 2017 against the predictions from both the RNN and LSTM models. Typically, the LSTM serves as a better predictor for time-series trends due to its ability to retain long-term memory. 


