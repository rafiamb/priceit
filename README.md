# PriceIt
### Airbnb Pricing Intelligence for Chicago Hosts

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

Airbnb hosts often price blindly. PriceIt predicts a competitive nightly rate based on location, property features, and amenities — helping Chicago hosts maximize revenue without leaving money on the table.

🔗 **Live Demo: [priceit.onrender.com](https://priceit.onrender.com)** *(first load may take 30-60 seconds to wake up on Render's free tier)*

---

## Project Background

Pricing an Airbnb listing is a common but underserved problem. Hosts who price too high lose bookings; those who price too low sacrifice revenue. Existing tools either require expensive subscriptions or offer little transparency into how prices are derived.

PriceIt is built specifically for new hosts — those setting up a listing for the first time who have no review history, booking data, or superhost status to rely on. The model is trained on 7,740 Chicago listings scraped from Inside Airbnb and predicts a competitive nightly rate based only on information a host would know before publishing their listing.

The data cleaning, EDA, feature engineering, and model training are documented in the notebook [here](notebooks/priceit.ipynb).

<img src="priceit.png" width="800">

---

## Model Performance

Trained on **7,740 Chicago Airbnb listings** scraped from Inside Airbnb. Listings above $528/night (top 5%) were excluded as they represent luxury properties outside the scope of typical hosts.

| Metric | Value |
|--------|-------|
| Test R² | 0.739 |
| MAPE | 25.3% |
| Median Absolute Error | $24.18 |
| Mean Absolute Error | $39.92 |

The model predicts nightly rates within **$24 of market price** for a typical Chicago listing.

**Why Median Absolute Error?**

Mean Absolute Error ($39.92) and RMSE ($62.27) are both inflated by luxury outliers in the dataset — listings priced at $500-$528/night where even a good prediction can be off by a large dollar amount. Median Absolute Error ($24.18) is the most honest metric for this use case because it reflects what a typical host at the median price of $152/night would actually experience. MAPE (25.3%) provides additional context as a percentage-based, scale-independent measure.

---

## Features

- Predicts nightly Airbnb price based on property details and amenities
- Displays a competitive price range based on model error
- Covers 75 Chicago neighborhoods and 10 property types
- 11 amenity flags including pool, hot tub, WiFi, gym, and more
- Designed for new hosts with no prior review history

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Model | XGBoost |
| Backend | FastAPI + Uvicorn |
| Frontend | HTML / CSS / JavaScript |
| Data | Inside Airbnb (web scraped) |
| Deployment | Render |

---

## Data

### Source
Data was sourced from [Inside Airbnb](https://insideairbnb.com), a publicly available dataset of Airbnb listings scraped from the platform. The Chicago dataset was scraped on **September 22, 2025** and originally contained **8,660 listings**.

### Cleaning
The raw dataset had significant data quality issues due to scraping errors that produced faulty or missing values.

- **Missing prices:** 835 listings dropped, leaving 7,825
- **Missing bathrooms:** recovered by parsing the `bathrooms_text` column (e.g. "1 bath", "Shared half-bath"); 13 unrecoverable listings dropped
- **Missing bedrooms:** 6 listings dropped
- **Faulty bed counts:** `beds` excluded from modeling entirely due to widespread scraping errors returning 0
- **Outliers:** listings above $528/night (95th percentile) excluded; final training set: **7,740 listings**
- **Price transformation:** log-transformed to normalize the right-skewed distribution and improve model performance

### Feature Engineering

Features were deliberately chosen based on what a brand new host would know before publishing their listing. Review scores, number of reviews, and superhost status were excluded because a new host has none of that data yet.

**Location**
- `neighbourhood_cleansed` — one-hot encoded across 75 Chicago neighborhoods
- Latitude and longitude tested but excluded (correlation ~0.13-0.14); neighborhood had stronger signal

**Property**
- `property_type` — one-hot encoded across top 10 types; stronger signal than `room_type`
- `instant_bookable` — binary encoded
- `minimum_nights` — captures short-stay vs long-stay positioning

**Size and comfort**
- `bedrooms`, `bathrooms`, `accommodates`
- `beds` excluded — highly correlated with bedrooms (>0.8) and unreliable due to scraping errors
- `bathrooms_per_guest` — engineered ratio to capture comfort relative to capacity
- `guests_per_bedroom` — captures how cramped a listing feels
- `guests_per_night` — `accommodates / minimum_nights`, captures per-person value for longer stays

**Amenities**
- `amenities_count` — total count (0.35 correlation with log price); proxy for overall listing quality
- 11 high-impact amenities individually encoded: pool, hot tub, A/C, washer, dryer, gym, balcony, kitchen, WiFi, lake access, city view

---

## Project Structure

```
PriceIt/
├── main.py                  # FastAPI backend and API endpoints
├── requirements.txt         # Python dependencies
├── notebooks/
│   └── priceit.ipynb        # Data cleaning, EDA, feature engineering, model training
├── static/
│   └── index.html           # Frontend UI
└── model/
    ├── priceit_model.pkl    # Trained XGBoost model
    ├── feature_columns.pkl  # Feature column order
    ├── neighborhoods.pkl    # Chicago neighborhood list
    └── property_types.pkl   # Property type list
```

---

## Running Locally

**1. Clone the repo**
```bash
git clone https://github.com/rafiamb/PriceIt.git
cd PriceIt
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Mac users — install OpenMP (required for XGBoost)**
```bash
brew install libomp
```

**4. Start the server**
```bash
uvicorn main:app --reload
```

**5. Open your browser at** `http://localhost:8000`

---

## Future Improvements

- Extend coverage to additional cities beyond Chicago
- Add seasonality features to account for peak travel periods
- Include review score features for established hosts
- Add a map visualization showing comparable listings in the area
- Allow hosts to compare their current price against the model's recommendation

---

## License
MIT License
