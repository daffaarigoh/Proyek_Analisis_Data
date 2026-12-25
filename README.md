# E-Commerce Data Analysis

An analysis of 99,441 orders from a public Brazilian e-commerce dataset, from raw tables to a Streamlit dashboard.

**[Open the live dashboard](https://proyekdaffaarigoh.streamlit.app/)** · [Read the notebook](Proyek_Analisis_Data.ipynb) (in Indonesian)

![Dashboard with the sales trend over time and the top 10 cities](docs/dashboard.webp)

## Questions

1. How do purchases change over time, and when do they shift the most?
2. Which regions buy the most?

## Findings

- **Orders grew through 2017 and peaked in November 2017** with 7,544 orders, the highest month in the dataset.
- **São Paulo state places 42% of all orders** (41,746), followed by Rio de Janeiro (13%) and Minas Gerais (12%).
- **São Paulo is also the top city**, well ahead of Rio de Janeiro.

## How it was done

```mermaid
flowchart LR
    A[Nine raw tables] --> B[Assess missing and duplicate data]
    B --> C[Clean and join]
    C --> D[Explore trends and regions]
    D --> E[RFM analysis]
    D --> F[Streamlit dashboard]
```

- **Assess:** checked every table for missing values and duplicates. The geolocation table alone had 261,831 duplicate rows.
- **Clean:** removed duplicates, fixed date columns, and dropped columns the analysis did not need.
- **Explore:** joined orders, customers, items, and products to compare periods, places, and categories.
- **RFM:** measured how recently, how often, and how much each customer bought.

## Run it locally

Use **Python 3.11**. The pinned Streamlit version is older than the newest Python releases.

```bash
git clone https://github.com/daffaarigoh/Proyek_Analisis_Data.git
cd Proyek_Analisis_Data
python -m venv .venv
.venv\Scripts\activate        # macOS or Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run Dashboard/dashboard.py
```

Run the last command from the main folder, because the dashboard reads `./Dashboard/main_data.csv`.

## Files

| Path | Content |
|---|---|
| `Proyek_Analisis_Data.ipynb` | The full analysis |
| `Dashboard/dashboard.py` | The dashboard, with a filter by customer state |
| `Dashboard/main_data.csv` | The joined data used by the dashboard |
| `Data/` | The nine original tables |

## Good to know

- The dashboard counts rows in the joined data, which has one row per item. Its totals are therefore higher than the order counts above.
- The last two months have almost no records, so the drop at the end of the chart is a gap in the data, not a fall in sales.

## Data source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle.
