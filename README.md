# Global Festival Impact Analyzer


**Live demo:** [Open Festival Coverage Explorer](https://rybnd.github.io/Global-Festival-Impact-Analyzer/)

> The displayed counts are read from this repository's CSV. They measure matching news rows and mentions, not economic impact.


Analyze festival-related coverage in Indian financial news.

- **Dataset:** Indian Financial News Articles (2003–2020), 50,000 rows in the committed CSV
- **Tech:** Python, Pandas, NLTK/VADER, Jupyter

## Interactive visual demo

Open [demo/index.html](demo/index.html) in a browser. It works offline and shows precomputed values from the complete CSV, an annual chart, festival ranking, and searchable matching rows.

The demo uses case-insensitive whole-word matching in titles and descriptions: **26 matching dataset rows and 27 festival mentions**. The notebook currently uses substring matching, which can produce different counts (for example, “Holi” can also match “holiday”). These values describe news coverage; they do not establish festival spending or economic impact.

## Notebook

1. Install dependencies: `pip install -r requirements`
2. Open `Global-Festival-Impact-Analyzer.ipynb` and run the cells in order.

## Credits

Indian Financial News dataset from Kaggle, by hkapoor.
