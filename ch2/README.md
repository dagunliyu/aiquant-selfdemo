# AIQuant Self-Demo Channel 2 Project

This project contains Python scripts for quantitative finance data collection and multi-factor stock selection.

## Prerequisites

1.  **Python Environment**: Ensure you have Python installed (3.8+ recommended).
    Dependency installation:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Dependencies**:
    - `pandas`
    - `akshare`
    - `tushare` (requires token)
    - `requests`
    - `openpyxl`

3.  **Special Requirements**:
    - **QMT / miniQMT**: Scripts ending with `-QMT.py` or using `xtquant` library require the QMT software to be installed and running. `xtquant` is usually provided by the brokerage software and cannot be installed via pip.
    - **Tushare Token**: Scripts using `tushare` require a valid token set in the environment variable `TUSHARE_TOKEN` or in the script configuration.

## Running Scripts

You can run scripts directly using Python from the root directory:

```bash
# Example: Download minute data using AkShare
python "CASE-数据采集/分钟数据-akshare.py"

# Example: Run multi-factor screening
python "CASE-多因子选股/多因子选股-筛选1.py"
```

## Troubleshooting

-   **ModuleNotFoundError: No module named 'xtquant'**: This means you are trying to run a QMT script outside of the QMT environment or without `xtquant` installed.
-   **Tushare fetch errors**: Ensure you have a valid token and sufficient permissions/points on Tushare.
