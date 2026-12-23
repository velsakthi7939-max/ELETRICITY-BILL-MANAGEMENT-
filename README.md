# ELETRICITY-BILL-MANAGEMENT-
PowerTrack is a lightweight, responsive web application for tracking
household electricity usage and estimating electricity costs. It is
built with **Python**, **Flask**, and **SQLite**.

## Features

-   **Meter reading log:** Record electricity meter readings by date.
-   **Usage calculation:** Calculate the units (kWh) used between
    consecutive readings.
-   **Monthly summary:** View the units recorded for the current month
    and an estimated bill so far.
-   **Appliance-wise estimate:** Estimate monthly electricity
    consumption and cost based on each appliance's wattage, daily usage
    hours, and quantity.
-   **Input validation:** Check meter readings and appliance details
    before saving.
-   **Responsive interface:** Use the web page on desktop and mobile
    devices.
-   **Appliance management:** Add appliances and delete entries that are
    no longer needed.

## Requirements

-   Python 3.9 or newer
#NAME?

## Installation and Setup

1.  **Get the project files** and open a terminal in the project
    directory.

2.  **Install Flask:**

    ``` bash
    pip install flask
    ```

3.  **Start the application:**

    ``` bash
    python app.py
    ```

4.  **Open the app** in your browser:

    <http://127.0.0.1:5000>

The SQLite database file, `powertrack.db`, is created automatically when
the application accesses the database.

## Project Files

  File                 Description
  -------------------- ---------------------------------------------------
  `app.py`             Main Flask application and source code
  `requirements.txt`   Python dependency list (Flask)
  `powertrack.db`      SQLite database, created automatically at runtime

## How to Use

### 1. Record meter readings

-   Open the **Meter readings** section.
-   Select the date of the reading.
-   Enter the meter reading in kWh.
-   Select **Save**.
-   After at least two readings have been entered, the app displays the
    units used since the previous reading.

Readings are listed by date. The application checks that a new reading
fits chronologically between earlier and later readings.

### 2. Add appliances

-   Open the **Appliances** section.
-   Enter the appliance name.
-   Enter its power rating in watts.
-   Enter the average number of hours it runs per day.
-   Enter the quantity.
-   Select **Add**.

The app estimates each appliance's monthly consumption using a 30-day
month:

`Monthly kWh = Watts 脳 Hours per day 脳 Quantity 脳 30 梅 1000`

Use **Delete** beside an appliance to remove it.

### 3. View the estimates

The summary card displays:

-   Units recorded during the current month
-   Estimated bill based on those units
-   Estimated appliance consumption for 30 days
-   Estimated appliance bill

## Electricity Tariff Configuration

The tariff values in `app.py` are examples and should be replaced with
the rates from your electricity provider.

The example configuration is:

``` python
SLABS = [(100, 5.0), (200, 8.0), (None, 11.0)]
FIXED_CHARGE = 100.0
```

`SLABS` contains the example unit slabs and per-unit rates.
`FIXED_CHARGE` is the example fixed charge. Update these values to match
your provider's tariff before relying on the bill estimates.

## Data and Calculation Notes

-   Meter readings and appliance details are stored in the local SQLite
    database, `powertrack.db`.
-   Units between two consecutive readings are attributed to the month
    of the **later reading**.
-   Appliance estimates assume the entered daily usage continues for 30
    days.
-   Bill amounts are estimates calculated using the configured example
    slab rates and fixed charge. Actual bills may differ because
    provider tariffs, taxes, fees, and billing rules may vary.

## Security and Deployment

This application is intended for **single-user local use**.

Before making it accessible online:

-   Add an authentication/login system.
-   Use a production-ready WSGI server and deployment configuration
    instead of the Flask development server.
-   Set a strong, persistent `SECRET_KEY` through an environment
    variable.
-   Review and configure database access, HTTPS, and other production
    security requirements.

Optional environment variables supported by the application:

-   `SECRET_KEY` --- Flask session signing key.
-   `POWERTRACK_DB` --- SQLite database file path. Defaults to
    `powertrack.db`.

## Troubleshooting

-   **Flask is missing:** Run `pip install flask` in the Python
    environment used to start the app.
-   **The page does not open:** Confirm that `python app.py` is still
    running, then visit `http://127.0.0.1:5000`.
-   **Bill estimate looks incorrect:** Check that `SLABS` and
    `FIXED_CHARGE` in `app.py` match the intended tariff.
-   **Database location:** If needed, set `POWERTRACK_DB` to the desired
    SQLite database path before starting the application.

------------------------------------------------------------------------

**PowerTrack** --- a simple way to monitor electricity usage and
estimate household energy costs.
<img width="505" height="3221" alt="image" src="https://github.com/user-attachments/assets/c8f86d74-89fe-4500-9a76-7bac132d623a" />
