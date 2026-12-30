# Car Price Predictor

A full-stack machine learning application that estimates used vehicle prices using historical and recent marketplace listings.

**[Live Website](https://www.carvaluepredictor.com/)**

<p align="center">
  <img width="650" alt="Car Price Predictor" src="https://github.com/user-attachments/assets/2b8781f0-1739-4923-9e78-7cf560e17d01" />
</p>


I independently developed this project over approximately a year to explore machine learning, large-scale data processing and full-stack web development.

## Features

- Predicts used vehicle prices using a Random Forest regression model.
- Supports Canadian and American vehicle markets.
- Accounts for vehicle year, mileage, manufacturer and model.
- Applies adjustments for condition, accident history and regional differences.
- Finds comparable marketplace listings.
- Supports currency and mileage unit conversions.

## Machine Learning

The model uses scikit-learn's `RandomForestRegressor` and was developed using datasets containing over **437,000 vehicle listings**.

The data preparation process includes:

- Cleaning and standardizing vehicle information
- Separating manufacturer and model information
- Removing invalid listings and handling missing values
- Encoding categorical variables for model training

## Development Challenges

### Large-Scale Data Processing

After encountering memory limitations while opening a dataset containing over 400,000 rows, I developed separate Python utilities to programmatically clean, filter and manipulate vehicle data.

### Outdated Training Data

Initial predictions were less reliable for newer vehicles. To supplement historical datasets with recent marketplace data, I developed a separate Craigslist web scraper that extracted vehicle specifications and listing prices.

### Full-Stack Integration

I connected a Python machine learning pipeline to a Node.js backend through subprocess communication, allowing users to generate predictions through a React frontend.

## Tech Stack

| Component | Technologies |
|-----------|--------------|
| Frontend | React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express |
| Machine Learning | Python, scikit-learn, pandas |
| Model | Random Forest Regression |
| Deployment | Render |

**Development Note:** The frontend interface was developed with the assistance of AI coding tools.

## Installation

### Prerequisites

- Node.js 18+
- Python 3.8+
- pip

### Setup

```bash
git clone https://github.com/SarpDonmez/CarPricePredictor.git
cd CarPricePredictor
npm install
```

### Install Python Dependencies and Train the Model

```bash
cd server/python
pip install -r requirements.txt
python car_price_model.py train
```

### Run the Application

```bash
cd ../..
npm run dev
```

Trained model files are excluded from version control due to their size.

## Limitations and Future Improvements

- Improve prediction accuracy for underrepresented vehicle models.
- Reduce prediction latency and optimize model loading.
- Incorporate additional features such as trim, engine size and transmission.
- Improve training data coverage as market conditions change.

Predictions are estimates based on vehicle listing prices and may differ from actual transaction prices.
