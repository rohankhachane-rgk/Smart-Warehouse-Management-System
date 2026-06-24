# Smart Warehouse Management System

## Overview

Inventra is a warehouse and inventory management system designed to streamline stock tracking, order management, and demand forecasting. The platform provides intelligent inventory insights and predictive analytics to help businesses optimize warehouse operations and reduce stock shortages.

## Features

* Inventory Management

  * Track products and stock levels in real time.
  * Monitor inventory movement and availability.

* Order Tracking

  * Manage incoming and outgoing orders efficiently.
  * Maintain accurate warehouse records.

* Demand Forecasting

  * Predict future inventory requirements using data analytics.
  * Support better procurement and stocking decisions.

* Reorder Alerts

  * Generate automated alerts for low-stock products.
  * Reduce the risk of stockouts.

* Warehouse Optimization

  * Improve storage planning and inventory allocation.
  * Enhance operational efficiency.

## Tech Stack

### Backend

* Python
* Django

### Database

* PostgreSQL

### Data Analytics & Forecasting

* Pandas
* Prophet
* SciPy

### Additional Libraries

* Transformers
* Requests

## Project Structure

```text
Inventra/
│
├── manage.py
├── inventory/
├── warehouse/
├── forecasting/
├── requirements.txt
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Inventra.git
cd Inventra
```

### Create Virtual Environment

```bash
python -m venv env
```

### Activate Virtual Environment

Windows:

```bash
env\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

If requirements.txt is unavailable:

```bash
pip install django pandas prophet requests scipy transformers
```

### Apply Migrations

```bash
python manage.py migrate
```

### Run Server

```bash
python manage.py runserver
```

Server will start at:

```text
http://127.0.0.1:8000/
```

## API Endpoints

### Sales Forecast

```text
/forecast_sales/<product_id>/
```

### Demand Prediction

```text
/forecast_demand_level/<product_id>/
```

### Optimal Product Placement

```text
/optimal_placement/<product_id>/
```

### Reorder Alerts

```text
/calculate_reorder_alerts/<product_id>/
```

## Future Enhancements

* User Authentication & Role Management
* Interactive Analytics Dashboard
* Real-Time Inventory Monitoring
* Cloud Deployment
* AI-Based Supply Chain Optimization


