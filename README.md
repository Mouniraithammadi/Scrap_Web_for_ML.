# Ingredient Catalog Dataset Builder

[MAIN.py](MAIN.py) collects ingredient listings from Ingredients Online and saves product names, links and displayed prices in `products.json`. Selenium handles navigation and sign-in. Beautiful Soup parses the returned pages.

## Output format

The collector uses the key `pric` for the displayed price. Keep that spelling when reading existing exports or explicitly rename the field during data preparation.

```json
{"name": "Example ingredient", "link": "/example-product", "pric": "$12.00"}
```

This example illustrates the field names. Check the price text for units, currency, and missing values before converting it to a number.

## Running a sample

1. Prepare a Python environment with Selenium, Requests and Beautiful Soup. Review the browser setup and use your own authorized account with credentials stored outside the script.
2. Choose a single listing page and check that its product links and price elements still match the selectors.
3. Run `python MAIN.py` from a directory where you can write the export. Back up any existing `products.json` first.

Page ranges are set separately for different searches. The export is a sample of the configured pages. Check for repeated product links across searches before using it for training or evaluation.

---

**Topics** · [python](https://github.com/topics/python) · [selenium](https://github.com/topics/selenium) · [beautifulsoup](https://github.com/topics/beautifulsoup) · [data-collection](https://github.com/topics/data-collection) · [json](https://github.com/topics/json)
