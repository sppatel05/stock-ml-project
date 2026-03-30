# stock-ml-project
Machine learning-based stock prediction system with realistic backtesting using Random Forest, feature engineering, and leakage-free pipeline.
# 📈 Stock Direction Prediction using Machine Learning

This project builds a machine learning pipeline to predict next-day stock direction and evaluates it using realistic backtesting.

##Features
- Moving averages (MA10, MA20)
- RSI (Relative Strength Index)
- Volume change

##Model
- Random Forest Classifier

##Strategy
- Predict next-day direction
- Take position based on probability threshold
- Apply transaction cost
- Evaluate using Sharpe ratio and drawdown

##Run Notebook (Colab)
[Open in Colab](https://colab.research.google.com/github/sppatel05/stock-ml-project/blob/main/Stock_market.ipynb)

##Key Learnings
- Avoiding data leakage is critical
- Financial markets are noisy and hard to predict
- Realistic backtesting is more important than high returns
