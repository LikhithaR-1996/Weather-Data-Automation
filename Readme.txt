# Weather Data Automation using n8n and OpenWeatherMap API

## Project Overview

This Project automates the process of fetching real- time weather data from the OpenWeatherMap API and storing it into Google sheets using an n8n workflow.

## Features

1. Fetches live weather data using the OpenWeatherMap API
2. Transforms and structures the data in n8n
3. Atomatically appends new entries to Google sheets
4. Optionally runs daily using n8n Schedule trigger

## Tech stack
- Python ('request' , 'pandas')
- OpenweatherMap API
- n8n
- Google sheets API


## How it works?

1. Python script fetches weather data via API
2. n8n workflow automates this process every day
3. weather data is cleaned using set node
4. This result is appended to google sheets automatically.

