# Automated WRF Data Acquisition Pipeline

## Overview
A high-integrity Python pipeline designed to automate the acquisition of GFS(Global Forecasting System) and GDX datasets for WRF-ARW initial and boundary conditions. This tool replaces manual click by click method, error-prone downloading processes with a single-command execution.

## Key Features
* **Integrity Validation:** Automatic checksum verification of GRIB2 files.
* **Hardware Safety:** Pre-download disk space assessment to prevent data corruption.
* **Research Ready:** Optimized for rapid setup of cyclone simulations (e.g., Cyclone Mocha, Remal).

## Usage
```bash
python main.py --start_date 20260501 --cycle 00
