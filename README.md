# Python Web Scraper

A small desktop web-scraping application built with Python and Tkinter.
Enter a page URL in the application and select **Extract** to collect its
page content.

## Repository layout

```text
MainView.py          Tkinter application entry point
core/                Page parsing and scraping logic
resources/spider.png Application icon
requirements.txt     Python dependencies
```

## Setup and run

```bash
python -m pip install -r requirements.txt
python MainView.py
```

The application writes extracted text files to the current working directory.
