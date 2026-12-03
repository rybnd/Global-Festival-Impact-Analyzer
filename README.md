# Global Festival Impact Analyzer


**Live demo:** [Open Festival Coverage Explorer](https://rybnd.github.io/Global-Festival-Impact-Analyzer/)

> The displayed counts are read from this repository's CSV. They measure matching news rows and mentions, not economic impact.


Analyze festival-related coverage in Indian financial news.

- **Dataset:** Indian Financial News Articles (2003–2020), 50,000 rows in the committed CSV
- **Tech:** Python, Pandas, NLTK/VADER, Jupyter

## Interactive visual demo

Open the [hosted Festival Coverage Explorer](https://rybnd.github.io/Global-Festival-Impact-Analyzer/) or [demo/index.html](demo/index.html) in a browser. Festival, year, and text filters update the visible article rows, counts, rankings, and annual chart; selecting a year highlights its bar. Clear filters restores the full dataset view.

The demo uses case-insensitive whole-word matching in titles and descriptions: **26 matching dataset rows and 27 festival mentions**. The notebook currently uses substring matching, which can produce different counts (for example, “Holi” can also match “holiday”). These values describe news coverage; they do not establish festival spending or economic impact.

## Notebook

1. Install dependencies: `pip install -r requirements`
2. Open `Global-Festival-Impact-Analyzer.ipynb` and run the cells in order.

## Credits

Indian Financial News dataset from Kaggle, by hkapoor.
