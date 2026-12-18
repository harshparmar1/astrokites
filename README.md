# AstroKites

AstroKites is a team-built weather data explorer. Choose a location and date range to explore historical temperature, precipitation, and wind data from [NASA POWER](https://power.larc.nasa.gov/). The web app presents the data in charts so you can compare conditions across dates.

## Try a historical weather query

1. Open the web app and go to **Forecast**.
2. Select a location, such as Bengaluru, and a complete past date range, such as January 1–31, 2024.
3. Click **Get Forecast Data**. Use the charts to compare temperature, rainfall, and wind over the selected period.

Historical data describes past conditions. Don't treat it as a live observation, an official weather forecast, or an emergency alert.

## How it works

```text
React interface → FastAPI backend → NASA POWER data
```

- [`AstroKites/`](./AstroKites): React and Vite frontend, including the weather charts and maps.
- [`Backend.py`](./Backend.py): FastAPI backend. The historical data endpoint is `POST /power-data`.
- [`requirements.txt`](./requirements.txt): Python dependencies for the backend.
- [`visualized_gui.py`](./visualized_gui.py): Separate Python desktop tool, not required to run the web app.

## Run the web app locally

Use Python 3.12 (the repository's [configured version](./.python-version)) and Node.js 22.12 or newer on a [Vite-supported release line](https://vite.dev/blog/announcing-vite7).

### 1. Start the API

From the repository root in PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn Backend:app --reload --port 8000
```

On macOS or Linux, use `python3.12 -m venv .venv` and replace `.\.venv\Scripts\python.exe` with `./.venv/bin/python`.

### 2. Start the frontend

Open a second terminal at the repository root:

```bash
cd AstroKites
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173), or use the URL printed by Vite. Keep both terminals running. If the page opens but a query returns no data, check the selected dates, internet connection, and backend terminal for errors.

## Data and credits

- Weather data: [NASA POWER API](https://power.larc.nasa.gov/docs/services/api/). Availability varies by location, date, and parameter.
- Map data: [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
- Built by the **AstroKites Team**.
