# Used Cars Market Analysis

Exploratory data analysis of Craigslist US vehicle listings to uncover pricing patterns, market concentration, and regional trends. Cleans ~426K raw listings to ~370K records and derives actionable insights on price drivers and inventory segmentation.

## Dataset

**Source:** Craigslist US vehicle listings. **Records:** ~426K raw, ~370K after cleaning. **Key fields:** price, year, odometer, manufacturer, model, condition, fuel, transmission, type, state, description, posting_date.

Place the dataset as `data/vehicles.csv`.

## Folder Structure

```
Used_Cars_Dataset/
├── Used_Car_Analysis.ipynb    # Main analysis notebook
├── README.md
├── LICENSE (MIT)
├── requirements.txt
├── data/
│   ├── vehicles.csv            # Source dataset
│   └── vehicles.csv.dvc        # DVC metadata
├── reports/
│   └── unique_models.csv       # Reference data
├── plots/                      # Generated visualizations
└── all_PLOTS/                  # Archive of plots
```

## How to Run

**Requirements:** Python 3.11+

```bash
# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook Used_Car_Analysis.ipynb
```

Execution order: Run cells sequentially from top to bottom. Data loading expects `data/vehicles.csv` to exist; if using a different path, update the path in the **Data Loading** cell.

## Key Findings

**Pricing Drivers:**
- Vehicle age and odometer mileage explain the most variance in numeric features; condition and title status (clean vs salvage) add meaningful predictive signals
- Automatic transmissions dominate (>85% of listings)

**Market Concentration:**
- Ford, Chevrolet, Toyota dominate by volume (~50% of listings)
- Trucks, sedans, SUVs comprise ~70% of market

**Regional Patterns:**
- Listing volume and average price vary sharply by state (2–3× differences)
- Higher-priced vehicles concentrate in coastal and high-income states

**Data Quality:**
- Description-based recovery via regex imputation recovered 110K+ missing condition values, 98K+ cylinder entries, 69K+ drive types
- Manufacturer extraction via model-based matching and keyword search preserved ~120K additional rows

## Limitations

- **No causality:** Analysis is observational; temporal and experimental validation needed for causal claims
- **Regex-based extraction:** Description flags (Bluetooth, GPS) use keyword matching; no ground truth validation
- **Price vs transaction:** Listing price ≠ sale price; selection bias likely (low/high outliers underrepresented)
- **Geographic bias:** Craigslist presence varies by state; rural markets undersampled
- **No VIN data:** Manufacturer, model, year rely on user-reported fields; no independent validation

## License

MIT License — see LICENSE file.
