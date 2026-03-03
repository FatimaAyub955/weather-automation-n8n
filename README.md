# weather-automation-n8n
Automated daily weather email using n8n and OpenWeather API

# Weather Automation Workflow (n8n)

This workflow automatically sends daily weather reports via email using OpenWeather API and n8n.

## Workflow Steps
1. **Schedule Trigger** – triggers daily at a set time
2. **HTTP Request** – fetches current weather data
3. **Set Node** – formats the weather data
4. **Email Node** – sends the formatted report

## How to Use
1. Import `workflow.json` into your n8n instance
2. Replace `YOUR_API_KEY_HERE` with your OpenWeather API key
3. Set the city and email recipient
4. Activate workflow

## Screenshots
See `/screenshots/` for workflow visualization.
