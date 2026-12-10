# Plotter

Simple Plotter using Streamlit: upload a CSV file, pick the x and y columns, and get a scatter plot.

## Features

- **Single Plotter**: scatter plot of one column against another, with optional least-squares line fit (slope, intercept, R²) and a PNG download of the plot.
- **Multiple Plotter**: plot several y columns against one x column.
- **Conversion to CSV**: steps for turning table data into a CSV file.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Then open the URL Streamlit prints (default http://localhost:8501).

## License

Apache License 2.0. See [LICENSE](LICENSE).
