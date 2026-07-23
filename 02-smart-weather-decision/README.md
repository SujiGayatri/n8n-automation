# Day 2 - Smart Weather Decision

An n8n workflow that fetches real-time weather data from the **Open-Meteo API** and makes an automated decision based on the current temperature. Depending on whether the temperature exceeds a predefined threshold, the workflow generates either a **Hot Weather Alert** or a **Normal Weather Status**.

---

## Overview

This workflow demonstrates how to integrate an external REST API into n8n and use conditional logic to automate decision-making.

The workflow retrieves live weather information for **Hyderabad, India**, checks if the temperature is above **35°C**, and returns an appropriate weather alert with recommendations.

---

## Features

- Fetches real-time weather data using the Open-Meteo API
- Uses conditional logic with the **IF** node
- Generates weather-specific alerts
- Provides safety recommendations based on temperature
- Demonstrates API integration and workflow branching

---

## Workflow Architecture

```text
┌────────────────────┐
│ Manual Trigger     │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ HTTP Request       │
│ Open-Meteo API     │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ IF Node            │
│ Temperature > 35°C │
└───────┬───────┬────┘
        │       │
      TRUE    FALSE
        │       │
        ▼       ▼
┌────────────┐ ┌────────────┐
│ Hot Alerts │ │Cool Alerts │
└────────────┘ └────────────┘
```

---

## Nodes Used

### 1. Manual Trigger

Starts the workflow manually using **Execute Workflow**.

---

### 2. HTTP Request

Fetches live weather data from the **Open-Meteo Forecast API**.

**API Endpoint**

```
https://api.open-meteo.com/v1/forecast
```

**Parameters**

| Parameter | Value |
|-----------|-------|
| Latitude | 17.3850 |
| Longitude | 78.4867 |
| Current | temperature_2m, relative_humidity_2m, precipitation, wind_speed_10m |

---

### 3. IF Node

Checks whether the current temperature exceeds **35°C**.

Condition:

```text
temperature_2m > 35
```

If true, the workflow generates a heat alert.

Otherwise, it returns a normal weather status.

---

### 4. Hot Alerts (Set Node)

Executed when the temperature is above 35°C.

Returns:

| Field | Value |
|-------|-------|
| Status | HOT |
| Message | High temperature detected |
| Recommendation | Drink plenty of water and avoid outdoor activity during peak hours |

---

### 5. Cool Alerts (Set Node)

Executed when the temperature is 35°C or below.

Returns:

| Field | Value |
|-------|-------|
| Status | NORMAL |
| Message | Weather conditions are moderate |
| Recommendation | Continue normal outdoor activities |

---

## Sample Output

### Hot Weather

```json
{
  "status": "HOT",
  "message": "High temperature detected. Stay hydrated and avoid prolonged outdoor activity.",
  "recommendation": "Drink plenty of water and avoid going outside during peak afternoon hours."
}
```

---

### Normal Weather

```json
{
  "status": "NORMAL",
  "message": "Weather conditions are currently moderate.",
  "recommendations": "Enjoy your day and continue with normal outdoor activities."
}
```

---

## Concepts Learned

- REST API integration in n8n
- Making HTTP GET requests
- Working with JSON responses
- Conditional branching using the IF node
- Creating dynamic outputs with Set nodes
- Building simple rule-based automation

---

## How to Use

1. Import the workflow into n8n.
2. Open the workflow.
3. Click **Execute Workflow**.
4. The workflow fetches the latest weather data from Open-Meteo.
5. Based on the current temperature, it generates either a **HOT** or **NORMAL** weather alert.

---

## API Used

**Open-Meteo Forecast API**

Provides free weather forecasts and current weather data without requiring an API key.

---

## Workflow Purpose

This workflow is intended for learning:

- API integrations
- Decision-making logic
- Conditional workflows
- External data processing
- Weather automation use cases

---

## Possible Enhancements

- Send weather alerts via Email or Slack
- Trigger notifications on Telegram or WhatsApp
- Support multiple cities using dynamic coordinates
- Monitor humidity, rainfall, or wind speed thresholds
- Schedule automatic weather checks every hour
- Store historical weather data in Google Sheets or a database
- Create dashboards for weather monitoring

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to explore API integrations, conditional logic, and workflow automation using real-time weather data.