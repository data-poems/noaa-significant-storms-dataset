---
license: cc0-1.0
task_categories:
  - feature-extraction
language:
  - en
tags:
  - weather
  - storms
  - tornadoes
  - natural-disasters
  - noaa
  - geospatial
  - united-states
  - climate
  - meteorology
pretty_name: NOAA Significant US Storms (1950-2025)
size_categories:
  - 10K<n<100K
---

# NOAA Significant US Storms (1950-2025)

14,770 significant weather events from January 3, 1950, through October 30, 2025.

This subset of the NOAA Storm Events Database includes tornadoes, fatal events, and storms with $1M+ property damage. It contains no hurricanes and one tropical storm. Tornado F/EF ratings are not retained in the file. See the repository README for the documented filtering criteria and reproducibility limits.

## Dataset Structure

See `demo_notebook.ipynb` for data exploration examples.

## Usage

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("lukeslp/noaa-significant-storms")

# Or load from local files
import json
with open('noaa_significant_storms.json') as f:
    data = json.load(f)
```

## Citation

```bibtex
@dataset{noaa_significant_storms_2026,
  title = {NOAA Significant US Storms (1950-2025)},
  author = {Steuber, Luke},
  year = {2026},
  url = {https://huggingface.co/datasets/lukeslp/noaa-significant-storms}
}
```


## Distribution

- **GitHub**: [data-poems/noaa-significant-storms-dataset](https://github.com/data-poems/noaa-significant-storms-dataset)
- **Kaggle**: [lucassteuber/noaa-significant-us-storms](https://www.kaggle.com/datasets/lucassteuber/noaa-significant-us-storms)

## License

CC0-1.0
