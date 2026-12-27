# Transport Buddy

Transport Buddy is a web app for getting around Norway by public transport. You pick where you are and where you want to go, and it shows route options on a map together with nearby stops and the positions of buses, trains and ferries.

<img width="1280" height="800" alt="home-menu" src="https://github.com/user-attachments/assets/b657cd18-58c1-4d1e-9596-14866a4afb88" />

## Features

- **Trip search** with address suggestions for places in Norway, or your current location as the starting point.
- **Map** with vehicle markers that show the line number and point in the direction of travel. The app asks for new positions every 5 seconds.
- **Route options** drawn on the map, with walking legs dashed, and step-by-step details for the route you select.
- **Nearby stops** that appear as you zoom in, with the distance from you to each one.
- **Right-click menu** on the map to set the origin or destination, or to reset both.
- **Travel history** of your last 20 trips, saved in the browser, with one-click re-routing.
- **Weather haiku** on the home screen: the current weather, as told by an AI playing the philosopher Zhuangzi.
- **Settings** for dark mode and for the zoom level at which stops appear.

## Screenshots

![Map of Stavanger with vehicle markers showing their line numbers](docs/screenshots/map-light.png)

| Map (dark mode) | Nearby stops |
| --- | --- |
| ![Dark map of Stavanger with vehicle markers](docs/screenshots/map-dark.png) | ![Stops around the user's position in central Stavanger](docs/screenshots/stops-light.png) |

| Search with suggestions | Last trip (dark mode) |
| --- | --- |
| ![Address suggestions while typing an origin](docs/screenshots/search-light.png) | ![Last trip card on the home screen](docs/screenshots/trip-dark.png) |

| Home (light mode) | Settings |
| --- | --- |
| ![Home screen in light mode](docs/screenshots/home-light.png) | ![Settings page](docs/screenshots/settings-light.png) |

The three dots above the search box are the loading state of the weather haiku, which needs API keys to appear.

## How it works

| Part | Built with | What it does |
| --- | --- | --- |
| `frontend/` | React 19, TypeScript, Tailwind CSS, Leaflet | The home, map and settings pages |
| `backend/` | Express, TypeScript, Mongoose | The API that the frontend calls |
| MongoDB | | Stores the stops used on the map |
| `misc/GtfsRealtimeVehicle/` | .NET 8, Redis | Subscribes to Entur's SIRI vehicle feed and serves the latest positions |
| `misc/GtfsShapeImporter/` | .NET 8 | Demo service that replays a single vehicle along a saved route |

### API

| Endpoint | Query parameters | Returns | Depends on |
| --- | --- | --- | --- |
| `GET /api/vehicles` | none | Current vehicle positions | The vehicle service |
| `GET /api/stops` | `lat`, `lon`, `radius` (degrees, up to 0.5) | Stops around a point | MongoDB |
| `GET /api/routes` | `origin`, `destination` (each `lat,lon`) | Route options | BusMaps on RapidAPI |
| `GET /api/weather-commentary` | `lat`, `lon` | The weather haiku | OpenWeather and OpenAI |

## Getting started

### You need

- Node.js 22 and npm
- MongoDB running on port 27017
- [MongoDB Database Tools](https://www.mongodb.com/docs/database-tools/), for `mongoimport`

### 1. Install

```bash
git clone https://github.com/Transport-Buddies/TransportBuddy
cd TransportBuddy
npm install
cd backend && npm install
cd ../frontend && npm install
```

If the `frontend` and `backend` folders are inside a subfolder of your clone, run these from that subfolder. Don't skip the first `npm install`: the frontend uses a package that is only listed in the top-level `package.json`.

### 2. Configure

Create `backend/.env`:

```ini
PORT=5000
MONGO_URI=mongodb://localhost:27017/transport_buddy
OPENAI_API_KEY=your-key
OPENWEATHER_API_KEY=your-key
RAPIDAPI_KEY=your-key
```

Create `frontend/.env`:

```ini
REACT_APP_API_URL=http://localhost:5000
REACT_APP_CARTO_KEY=your-key
REACT_APP_GOOGLE_API_KEY=your-key
```

You can also set these as environment variables on your computer. Restart `npm start` after changing them. Don't commit your `.env` files.

| Key | Used for | Without it |
| --- | --- | --- |
| `OPENAI_API_KEY` | Writing the weather haiku | The backend won't start. Any placeholder text gets it running, without the haiku. |
| `OPENWEATHER_API_KEY` | Current weather | No haiku |
| `RAPIDAPI_KEY` | Route options | No routes on the map |
| `REACT_APP_CARTO_KEY` | Map background ([free key from CARTO](https://carto.com/basemaps/apikey)) | The map shows an "API KEY REQUIRED" watermark |
| `REACT_APP_GOOGLE_API_KEY` | Address search | No address suggestions |

Address search uses the Google Maps JavaScript API with the Places library and geocoding. Browser keys are visible to anyone who opens the app, so restrict yours in [Google Cloud](https://console.cloud.google.com/apis/credentials) to your app's address (`http://localhost:3000`) and to the Maps JavaScript API, Places API (New) and Geocoding API.

### 3. Load the stops

From the `backend` folder:

```bash
mongoimport --uri mongodb://localhost:27017/transport_buddy --collection stops --type csv --headerline --file transit_data/stops.txt
```

This imports about 143,000 stops and only needs to be done once.

### 4. Run

Start the backend:

```bash
cd backend
npm run dev
```

Then start the frontend in a second terminal:

```bash
cd frontend
npm start
```

Open <http://localhost:3000> and allow location access when the browser asks.

### Run with Docker (The easier way)

You only need [Docker Desktop](https://www.docker.com/products/docker-desktop/). Create these three files next to the code:

`.env` in the top folder:

```ini
MONGO_URI=mongodb://mongodb:27017/transport_buddy
OPENWEATHER_API_KEY=your-key
RAPIDAPI_KEY=your-key
```

`backend/.env`:

```ini
PORT=5000
OPENAI_API_KEY=your-key
```

`frontend/.env`:

```ini
REACT_APP_API_URL=http://localhost:5000
REACT_APP_CARTO_KEY=your-key
```

Start everything:

```bash
docker compose up --build
```

The first time, load the stops from a second terminal:

```bash
docker compose cp backend/transit_data/stops.txt mongodb:/tmp/stops.txt
docker compose exec mongodb mongoimport --db transport_buddy --collection stops --type csv --headerline --file /tmp/stops.txt
```

Then open <http://localhost:3000>. To run it without Docker, follow the steps below.

## Known issues

- **Vehicles:** the address of the vehicle service is hard-coded in `backend/src/routes/index.ts`. If that service is offline, no vehicles appear. The service is started by hand with `dotnet run`. For local testing, `backend/vehicles.json` holds a saved snapshot that you can serve at `http://localhost:5052/vehicles`, using the commented-out address in the same file.
- **Docker Compose:** `docker-compose up --build` does not give a working app yet. `lucide-react` is missing from `frontend/package.json`, and `PORT` and `OPENAI_API_KEY` are not passed to the backend container.
- **Line numbers:** Kolumbus, Vy and some other operators send only a line id, so the backend looks the number up in `backend/transit_data/routes.txt`. When an operator changes its lines, new ones show a vehicle ID or a blank marker until you replace that file with the latest `routes.txt` from [Entur's GTFS data for Norway](https://storage.googleapis.com/marduk-production/outbound/gtfs/rb_norway-aggregated-gtfs.zip) (a download of over 500 MB).
- **Address suggestions:** if the page loads before the Google Maps script does, suggestions stay off. Opening Settings and going back to the home page turns them on.

## License

MIT. See [LICENSE](LICENSE).
