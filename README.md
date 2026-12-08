# Movie Success Analysis

What makes a movie profitable? An exploratory analysis of a movie dataset (budget, revenue, votes, popularity, genres, cast and production companies), done as a mini-project in the Digital Egypt Pioneers Initiative (DEPI).

## Questions answered

- **Top performers:** the 10 production companies with the highest total net profit
- **Audience vs. profit:** how vote counts and popularity relate to profitability
- **Genres:** the most-produced and the highest-grossing genres
- **Cast:** which actors appear most often in profitable movies

## Files

| File | Contents |
|---|---|
| `Data_Cleaning_WithPandas_Bonus1.ipynb` | Cleaning, feature engineering (net profit) and visualisations |
| `data.csv` | Cleaned dataset |
| `Movies_mini_Project_Notebook.pdf` | Exported notebook with all charts |
| `Power_point.pptx` | Presentation of the findings |

## Run it

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
jupyter notebook Data_Cleaning_WithPandas_Bonus1.ipynb
```

The SQL part expects a local SQL Server database; set `DB_USER` and `DB_PASSWORD` as environment variables before running those cells.

## Tech stack

Python · pandas · Matplotlib · seaborn · Plotly · SQL Server
