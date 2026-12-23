# WATR — Web-Based Geographic Information System

WATR is a Web-Based Geographic Information System (WebGIS) designed to visualize and explore the distribution of refill drinking water depots across Central Bogor, West Java, Indonesia.

The application provides an interactive map and location-based information to help users discover water depots, explore their distribution, and access relevant details about available services.

## Features

- **Interactive Map** — Visualize refill drinking water depot locations using Leaflet.js and OpenStreetMap.
- **Depot Exploration** — Browse depot information, including addresses, prices, operating hours, and delivery availability.
- **Search and Filtering** — Find depots and filter locations by urban village.
- **Spatial Data Visualization** — Display geographic boundaries and location data using GeoJSON.
- **Location-Based Information** — Explore depot details and their geographical distribution across Central Bogor.
- **Multilingual Interface** — Support for Indonesian and English language selection.

## Project Coverage

- **Study Area:** Central Bogor District, Bogor City, West Java, Indonesia.
- **Mapped Depots:** 7 refill drinking water depots.
- **Administrative Coverage:** 11 urban villages.

## Tech Stack

**Backend**
- PHP 8.3
- Laravel 13

**Frontend**
- Blade Templates
- JavaScript
- Tailwind CSS 4
- Vite

**Mapping & Geospatial**
- Leaflet.js
- OpenStreetMap
- GeoJSON
- Turf.js

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- PHP 8.3 or later
- Composer
- Node.js and npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/lianadna/watr-GIS.git
cd watr-GIS
```

2. Install PHP dependencies:

```bash
composer install
```

3. Create the environment file:

```bash
cp .env.example .env
```

4. Generate the application key:

```bash
php artisan key:generate
```

5. Run database migrations:

```bash
php artisan migrate
```

6. Install frontend dependencies:

```bash
npm install
```

7. Build frontend assets:

```bash
npm run build
```

8. Start the Laravel development server:

```bash
php artisan serve
```

Open the application at `http://127.0.0.1:8000`.

For frontend development with Vite, run:

```bash
npm run dev
```

## Project Context

WATR was developed as an academic project focused on applying Geographic Information Systems (GIS) concepts to a web-based mapping application. It combines web development and geospatial data visualization to present location-based information in an accessible format.

## License

This project was developed for academic purposes.
