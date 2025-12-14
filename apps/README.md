# Smart Home Sensor Management API

## Prerequisites

- Docker and Docker Compose

## Architecture

This project consists of three services:

1. **PostgreSQL Database** - Stores sensor data (port 5432)
2. **Temperature API** - Mock external temperature sensor service (port 8081)
3. **Smart Home App** - Main application for sensor management (port 8080)

## Getting Started

### Option 1: Using Docker Compose (Recommended)

The easiest way to start all services is to use Docker Compose:

```bash
./init.sh
```

This script will:

1. Build and start PostgreSQL, Temperature API, and Smart Home App containers
2. Initialize the database with the schema from `smart_home/init.sql`
3. Wait for all services to be ready
4. Display information about how to access the APIs

Alternatively, you can run Docker Compose directly:

```bash
docker-compose up -d
```

**Services will be available at:**
- Smart Home API: http://localhost:8080
- Temperature API: http://localhost:8081
- PostgreSQL: localhost:5432

### Option 2: Manual setup

If you prefer to run the application without Docker:

1. Start the PostgreSQL database:

```bash
docker-compose up -d postgres
```

2. Build and run the application:

```bash
go build -o smarthome
./smarthome
```

## API Testing

A Postman collection is provided for testing the API. Import the `smarthome-api.postman_collection.json` file into Postman to get started.

## API Endpoints

### Smart Home API (port 8080)

- `GET /health` - Health check
- `GET /api/v1/sensors` - Get all sensors
- `GET /api/v1/sensors/:id` - Get a specific sensor
- `POST /api/v1/sensors` - Create a new sensor
- `PUT /api/v1/sensors/:id` - Update a sensor
- `DELETE /api/v1/sensors/:id` - Delete a sensor
- `PATCH /api/v1/sensors/:id/value` - Update a sensor's value and status

### Temperature API (port 8081)

- `GET /health` - Health check
- `GET /temperature?location={location}` - Get random temperature by location
- `GET /temperature/{id}` - Get random temperature by sensor ID

**Example requests:**

```bash
# Get temperature by location
curl "http://localhost:8081/temperature?location=Living%20Room"

# Get temperature by sensor ID
curl "http://localhost:8081/temperature/1"

# Response format
{
  "value": 23.45,
  "unit": "°C",
  "timestamp": "2024-12-14T12:00:00Z",
  "location": "Living Room",
  "status": "active",
  "sensor_id": "1",
  "sensor_type": "temperature",
  "description": "Temperature sensor in Living Room"
}
```

**Note:** Temperature values are randomly generated between 18°C and 28°C and will be different on each request.
