# Troubleshooting

This guide covers common problems when running QuantEngine v2, the Streamlit quantitative strategy lab.

## The dashboard does not start

- Confirm that you are using Python 3.11 or newer.
- Install dependencies in a fresh virtual environment with pip install -r requirements.txt.
- Start the app with streamlit run app.py and open http://localhost:8501. If port 8501 is already in use, stop the other process or choose another port.

## Market data does not load

- Check your internet connection. Historical price data is fetched through yfinance.
- Confirm that the ticker uses the expected NSE format, for example RELIANCE.NS.
- Try a shorter date range and one stock first to rule out a problem with a large request.

## Charts or metrics look wrong

- Check the selected strategy preset, date range and stock universe before comparing metrics.
- Remember that trades fill at the next-bar open by default, so results can differ from a same-bar backtest.
- Read the relevant notes in docs/ for regimes, NSE costs and walk-forward optimisation before assuming a calculation bug.

## Still stuck

Open an issue with your Python version, the command you ran, the ticker and date range you selected, and the full error message.
