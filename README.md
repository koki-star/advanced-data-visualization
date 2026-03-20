# Advanced Data Visualization

## Overview

This project focuses on creating different types of data visualizations to explore and understand datasets. The goal is to use visual storytelling to identify patterns, relationships, and trends in the data.

In this project, I created three types of charts:

- Bubble Chart
- Funnel Chart
- Candlestick Chart

---

## Datasets

I used two datasets from Kaggle:

1. **Superstore Dataset** - [Kaggle Link](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
  - Contains data about sales, profit, quantity, and product categories
  - Used for the Bubble Chart and Funnel Chart
2. **Stock Market Dataset** - [Kaggle Link](https://www.kaggle.com/datasets/bismasajjad/stock-market-data)
  - Contains stock price data such as open and close values over time
  - Used for the Candlestick Chart

---

## Why I Chose These Datasets

I chose the Superstore dataset because it is easy to understand and includes useful business data like sales, profit, and categories. It works well for exploring relationships and performance.

I chose the stock market dataset because it is suitable for showing how prices change over time, which makes it a good fit for a candlestick chart.

---

## Visualizations

### 1. Bubble Chart

The bubble chart shows the relationship between sales and profit. The size of each bubble represents quantity, and colors represent different product categories.

<details>
<summary>Click to view Bubble Chart</summary>

![Bubble Chart](screenshots/bubble-chart.png)

</details>

### 2. Funnel Chart

The funnel chart shows how the data decreases from total sales to positive profit and then to high-profit records. It helps visualize how many records remain at each stage.

<details>
<summary>Click to view Funnel Chart</summary>

![Funnel Chart](screenshots/funnel-chart.png)

</details>

### 3. Candlestick Chart

The candlestick chart shows stock price movement over time. Since the dataset only had open and close values, the high and low values were created from those columns to build the chart.

<details>
<summary>Click to view Candlestick Chart</summary>

![Candlestick Chart](screenshots/candlestick-chart.png)

</details>

---

## Project Structure

```
advanced-data-visualization/
│
├── data/
│   ├── superstore.csv
│   └── stock_market.csv
│
├── screenshots/
│   ├── bubble-chart.png
│   ├── funnel-chart.png
│   └── candlestick-chart.png
│
├── advanced_data_visualization.ipynb
├── .gitignore
└── README.md
```

---

## How to Run

1. Open the project folder
2. Open `advanced_data_visualization.ipynb`
3. Run each cell in order
4. The charts will be displayed in the notebook

---

## Notes

- The candlestick chart uses derived high and low values because the dataset only included open and close prices.
- Screenshots of all charts are included in the `screenshots` folder.

---

## Author

Kokob Haile