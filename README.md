# 🌦️ IoT Sensor Monitor — Environmental & Air-Quality Monitoring Platform

![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Flask](https://img.shields.io/badge/Backend-Flask-black)
![MongoDB](https://img.shields.io/badge/Database-MongoDB%20Atlas-green)
![Streamlit](https://img.shields.io/badge/Interface-Streamlit-red)

A database-driven environmental monitoring application developed using **Python, Flask, Streamlit, and MongoDB Atlas**.

The project monitors weather and air-quality indicators for Hyderabad, Sindh, Pakistan. It integrates historical weather archive records and hourly API-based meteorological data, stores them in MongoDB, and provides interactive dashboards and analytical operations.

**Project dashboard branding:** SensorSense

> **Data Provenance:** This project uses Open-Meteo historical archive data and hourly weather and air-quality API data. Physical IoT sensor hardware is not used. The application demonstrates IoT-style environmental monitoring, database management, and analytics using API-based telemetry.

## 📌 Project Objectives

- Develop an environmental monitoring web application.
- Integrate external weather and air-quality data sources.
- Store and manage environmental records using MongoDB Atlas.
- Implement CRUD operations for sensor management.
- Analyze environmental readings through MongoDB aggregation pipelines.
- Demonstrate database indexing and query optimization using `explain()`.
- Implement advanced MongoDB features, including geospatial queries and time-series collections.

## ✨ Main Features

### 1. Environmental Monitoring Dashboard
- Weather monitoring for Hyderabad.
- Temperature and humidity measurements.
- Air-quality indicators including PM2.5, PM10, and AQI.
- Environmental summaries and monitoring statistics.

### 2. Interactive Web Application
- Flask-based web dashboard.
- Streamlit-based interactive interface.
- Responsive frontend using HTML, CSS, and JavaScript.
- Separate dashboard sections for weather, analytics, sensors, readings, history, and alerts.

### 3. Sensor Management
- Create new sensor records.
- Retrieve sensor information.
- Update sensor details and operational status.
- Delete sensor records.
- Validate sensor data through backend routes.

### 4. MongoDB Analytics
- Five aggregation pipelines.
- Temperature and humidity analysis.
- Hourly reading distribution.
- Daily temperature summaries.
- Temperature and humidity bucketing.

### 5. Advanced Database Features
- Geospatial indexing using `2dsphere`.
- Location-based queries using `$near`.
- MongoDB Time-Series collection.
- Compound indexing.
- Query execution analysis using `explain()`.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Database | MongoDB Atlas |
| Database Driver | PyMongo |
| Frontend | HTML, CSS, JavaScript |
| Interactive Interface | Streamlit |
| Data Processing | Pandas, NumPy |
| Visualization | Plotly |
| Data Source | Open-Meteo APIs |
| Geospatial Visualization | Folium, PyDeck |
| Version Control | Git and GitHub |

## 🏗️ System Architecture

```text
       Open-Meteo APIs
              |
       +------+------+
       |             |
 Historical       Hourly API
 Weather Data     Data
       |             |
       +------+------+
              |
       Data Processing
              |
              v
        MongoDB Atlas
              |
       +------+------+
       |             |
       v             v
   Flask Backend   Streamlit
       |
       v
   REST API Routes
       |
       v
   HTML / CSS / JS
       |
       v
  SensorSense Dashboard
```

## 🗄️ MongoDB Database Design

**Database Name:** `IoTSensorMonitor`

The database uses five core collections and an additional time-series collection.

| Collection | Purpose |
|---|---|
| `sensors` | Sensor identifiers, metadata, status, and location references |
| `readings` | Environmental readings, including temperature, humidity, PM2.5, PM10, and AQI |
| `locations` | Geographic monitoring locations and GeoJSON coordinates |
| `alerts` | Environmental alerts, severity, messages, and status |
| `maintenance_logs` | Sensor maintenance and inspection records |
| `sensor_readings_ts` | Dedicated MongoDB Time-Series collection |

### Database Relationships

```text
locations
    |
    v
 sensors
    |
    +------> readings
    |
    +------> alerts
    |
    +------> maintenance_logs
```

### Embedding vs. Referencing

The project demonstrates document-oriented data modeling and the use of references between collections.

Referencing is particularly suitable for readings because a sensor may generate many historical records. Keeping readings separate avoids unnecessary document growth and supports independent querying and indexing.

## 📊 MongoDB Aggregation Pipelines

Five aggregation pipelines are implemented and exposed through the application.

| No. | Pipeline | MongoDB Operators |
|---|---|---|
| 1 | Average temperature and humidity by sensor | `$match`, `$group`, `$avg`, `$sum` |
| 2 | Hourly reading distribution | `$group`, `$hour`, `$sort` |
| 3 | Daily temperature summary | `$match`, `$group`, `$dateToString`, `$min`, `$max`, `$avg` |
| 4 | Temperature range bucketing | `$bucket` |
| 5 | Humidity distribution bucketing | `$bucket`, `$avg` |

**Aggregation endpoint:**

`GET /api/aggregations/run`

## ⚡ Database Indexing & Performance

The project demonstrates MongoDB query optimization using indexes and `explain()`.

A compound index is implemented on the readings collection:

```javascript
db.readings.createIndex({
    sensor_id: 1,
    recorded_at: -1
})
```

The project compares:

- Collection Scan (`COLLSCAN`)
- Index Scan (`IXSCAN`)
- Documents examined
- Index keys examined
- Query execution plans

Detailed results and comparisons are available in:

`INDEX_PERFORMANCE.md`

## 🌍 Advanced MongoDB Features

### Geospatial Queries

- GeoJSON Point coordinates.
- `2dsphere` index on location coordinates.
- Nearby location queries using `$near`.
- Distance-based location filtering.

**Endpoint:**

`GET /api/locations/nearby`

Example:

```text
/api/locations/nearby?lon=68.3578&lat=25.3960&max_distance=50000
```

### Time-Series Collection

The project also demonstrates a dedicated MongoDB Time-Series collection:

` sensor_readings_ts `

Configuration:
- Time field: `recorded_at`
- Metadata field: `sensor_id`
- Granularity: `hours`

## 🔌 REST API Endpoints

| Method | Endpoint | Function |
|---|---|---|
| GET | `/api/health` | Check MongoDB connection |
| GET | `/api/counts` | Retrieve database counts |
| GET | `/api/sensors` | Retrieve sensor records |
| POST | `/api/sensors` | Create a sensor |
| GET | `/api/sensors/<sensor_id>` | Retrieve one sensor |
| PUT | `/api/sensors/<sensor_id>` | Update a sensor |
| DELETE | `/api/sensors/<sensor_id>` | Delete a sensor |
| GET | `/api/readings` | Retrieve latest readings |
| GET | `/api/alerts` | Retrieve alerts |
| GET | `/api/analytics` | Retrieve analytical summaries |
| GET | `/api/aggregations/run` | Execute five aggregation pipelines |
| GET | `/api/locations/nearby` | Find nearby locations |

## 📁 Project Structure

```text
IoT-Sensor-Monitor/
│
├── .devcontainer/
├── .streamlit/
│
├── docs/
│   ├── docs/
│   │   ├── aggregation_results.md
│   │   └── geospatial_feature.md
│   ├── INDEX_PERFORMANCE.md
│   └── schema_design.md
│
├── static/
│   ├── script.js
│   └── style.css
│
├── templates/
│   └── index.html
│
├── app.py
├── crud_routes.py
├── streamlit_app.py
│
├── import_hyderabad_data.py
├── import_weather_data.py
│
├── aggregation_tests.py
├── test_aggregation_pipeline.py
├── test_five_pipelines_live.py
├── test_geospatial.py
│
├── final_audit.py
├── master_audit.py
├── project_audit.py
│
├── INDEX_PERFORMANCE.md
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shanza438/Air-quality-tracker-IOT-sensor-monitor.git
```

### 2. Navigate to the Project

```bash
cd Air-quality-tracker-IOT-sensor-monitor
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

```env
MONGO_URI=your_mongodb_atlas_connection_string
MONGO_DB=IoTSensorMonitor
```

Do not commit `.env` or expose database credentials.

### 6. Run the Flask Application

```bash
python app.py
```

Open:

`http://127.0.0.1:5000`

### 7. Run the Streamlit Application

Alternatively, launch the Streamlit interface:

```bash
streamlit run streamlit_app.py
```

Open:

`http://localhost:8501`

Both interfaces use the configured MongoDB database.

## 🧪 Testing & Verification

The repository includes scripts for checking:

- Application API endpoints.
- Sensor CRUD operations.
- MongoDB aggregation pipelines.
- Geospatial queries.
- Database indexes and execution plans.
- Time-Series collection operations.
- Project and database audit checks.

Run individual tests from the project directory, for example:

```bash
python aggregation_tests.py
python test_geospatial.py
```

Some database tests require a working MongoDB Atlas connection and configured environment variables.

## 📚 Documentation

Additional technical documentation is available in the repository:

- `docs/schema_design.md` — MongoDB schema design.
- `INDEX_PERFORMANCE.md` — Index performance and `explain()` results.
- `docs/docs/aggregation_results.md` — Aggregation results.
- `docs/docs/geospatial_feature.md` — Geospatial implementation.

## 👩‍💻 Development

**Primary Developer: Shanza**

I carried out the majority of the project's implementation and development work, with substantial involvement in application development, frontend and backend functionality, MongoDB integration, data processing, and system workflows.

The project demonstrates practical experience in:

- Full-stack Python application development.
- Flask and Streamlit application development.
- REST API implementation.
- MongoDB schema design and database operations.
- External API integration.
- Data analytics and aggregation pipelines.
- Database indexing and query optimization.
- Geospatial and Time-Series database features.
- Application testing and debugging.

## 🎯 Learning Outcomes

- Practical understanding of MongoDB document databases.
- Designing collections and managing document relationships.
- Building RESTful CRUD functionality.
- Implementing aggregation pipelines.
- Evaluating query execution plans.
- Working with external environmental data APIs.
- Connecting database operations with interactive web interfaces.

## 🚀 Future Enhancements

- Integration with physical IoT sensor hardware.
- Additional environmental data sources.
- Advanced forecasting and predictive analytics.
- Automated environmental alert notifications.
- Expanded monitoring locations.
- Cloud deployment and scalability improvements.

## 📌 Repository

**GitHub:** [Air-quality-tracker-IOT-sensor-monitor](https://github.com/shanza438/Air-quality-tracker-IOT-sensor-monitor)

---

*Built with Python, Flask, Streamlit, and MongoDB Atlas.*

## Author

**Developed by:** Shanza  
**GitHub:** [@shanza438](https://github.com/shanza438)  
**Project Type:** Full-Stack Environmental Monitoring & Database Analytics


