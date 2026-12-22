# Python Web Scraper

A small desktop web scraper with a Tkinter GUI. Enter a URL in the application to extract page headings and save them to a text file.

## Requirements

- Python 3
- Tkinter (included with many Python installations; Linux users may need the system `python3-tk` package)
- Python packages listed in `requirements.txt`

## Getting started

```bash
python -m pip install -r requirements.txt
python MainView.py
```

Enter a page URL in the URL field and use the app's extract control. The scraper writes headings to a `<site-host>.txt` file in the current working directory.

## Project layout

```text
MainView.py       Tkinter application entry point
core/             Scraping and application logic
resources/        Application resources
requirements.txt  Python dependencies
```

## Notes

Only scrape pages you are allowed to access, and follow the target site's terms and rate limits. The project currently has no automated test suite.