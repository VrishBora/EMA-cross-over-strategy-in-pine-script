# Simple 5/20 EMA Crossover Indicator

## 📌 Project Description

This project is a **TradingView Pine Script v5 indicator** that plots
two Exponential Moving Averages (EMAs) --- a 5-period EMA and a
20-period EMA --- and generates visual **buy and sell signals** based on
their crossover behavior. It is designed to help traders quickly
identify trend changes and potential entry or exit points directly on
the chart.

------------------------------------------------------------------------

## ⚙️ Features

-   Plots **5 EMA (blue)** and **20 EMA (orange)** on chart\
-   Displays **Buy signal** when 5 EMA crosses above 20 EMA\
-   Displays **Sell signal** when 5 EMA crosses below 20 EMA\
-   Adjustable EMA lengths via input settings\
-   Clean visual markers for signals

------------------------------------------------------------------------

## 📊 How It Works

The indicator calculates two EMAs: - **Fast EMA** → Short-term trend
(default: 5) - **Slow EMA** → Longer-term trend (default: 20)

### Signal Logic

  Condition                         Signal
  --------------------------------- --------
  Fast EMA crosses above Slow EMA   Buy
  Fast EMA crosses below Slow EMA   Sell

Signals are plotted as: - ▲ Green triangle → Buy - ▼ Red triangle → Sell

------------------------------------------------------------------------

## 🛠 Installation

1.  Open **TradingView**
2.  Go to **Pine Editor**
3.  Paste the script
4.  Click **Add to Chart**

------------------------------------------------------------------------

## 🎛 Inputs

  Input               Default   Description
  ------------------- --------- -----------------------
  5 day EMA Length    5         Short-term EMA period
  20 day EMA Length   20        Long-term EMA period

You can change these values to suit different strategies or timeframes.

------------------------------------------------------------------------

## 📈 Use Cases

-   Trend-following strategies\
-   Entry/exit confirmation\
-   Scalping or swing trading\
-   Learning EMA crossover behavior

------------------------------------------------------------------------

## 📜 License

This script is licensed under the **Mozilla Public License 2.0**.

------------------------------------------------------------------------

## 👤 Author

**V10053**

------------------------------------------------------------------------

⭐ *If you find this useful, consider starring the repo!*
