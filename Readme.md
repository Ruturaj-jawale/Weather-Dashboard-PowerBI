# 🌦 Weather Forecast & Air Quality Dashboard – Power BI  

## 📌 Project Overview  
This project is an **interactive Power BI dashboard** built using data from the [WeatherAPI](https://www.weatherapi.com/).  
It provides **city-level weather and air quality insights**, including **7-day forecasts, precipitation, UV index, and air quality components**.  

The dashboard enables users to compare **different cities dynamically** and visualize **climate trends** interactively.  

---

## ⚙️ Data Source  
- **API Provider:** WeatherAPI  
- **Endpoint Used:** `/forecast.json` (7-day forecast + air quality)  
- **Data Format:** JSON  
- **Dynamic Selection:** Cities can be changed using filters  

---

## 🔄 ETL Process (Power Query)  
Data was prepared using **Power Query Editor** in Power BI:  
1. Connected to the WeatherAPI endpoint.  
2. Flattened nested JSON data (city metadata, forecast, air quality).  
3. Removed nulls and unnecessary fields.  
4. Applied proper data types (dates, decimals, text).  
5. Created relationships for city-level and daily forecast data.  
6. Final dataset loaded into Power BI model.  

---

## 📊 Dashboard Visuals  

The dashboard includes the following key visuals:  

- **🌍 City Selector** – Dropdown filter for city comparison.  
- **📌 City Conditions Cards** – Current weather conditions:  
  - Temperature  
  - Precipitation  
  - Pressure  
  - UV Index  
  - Air Quality (PM2.5, PM10, CO, O₃, NO₂, SO₂)  
- **📅 7-Day Forecast** – Table & line chart of daily weather conditions.  
- **📈 Weather Trends (Line Chart)** – Temperature & pressure variation.  
- **🌧 Rain Chances (Bar Chart)** – Daily precipitation probability.  
- **🌫 Air Quality Breakdown** – AQI components visualized by city.  

---

## 🚀 Features  
- **Dynamic city filter** for instant comparison.  
- **Real-time data pipeline** powered by WeatherAPI.  
- **ETL automation** using Power Query.  
- Clean & interactive dashboard UI.  

---

## 📂 Project Structure  

📦 Weather-Dashboard-PowerBI
┣ 📄 README.md # Documentation
┣ 📄 WeatherDashboard.pbix # Power BI dashboard file
┗ 📂 images
┣ 📂Background
┣ ┣Backgroud images 
┣📂 Icons
┣ ┣Icons images 


---

## 📝 How to Use  
1. Clone/download this repository.  
2. Open the `WeatherDashboard.pbix` file in **Power BI Desktop**.  
3. Update the **WeatherAPI key** inside **Power Query → Advanced Editor**.  
4. Refresh the dashboard to load live weather data.  
5. Use city filters & interact with visuals to explore conditions.  

---

## 📌 Future Enhancements  
- Historical trend analysis (last 30–90 days).  
- Geo-mapping with Power BI maps for location visualization.  
- Scheduled refresh in Power BI Service.  
- Mobile-optimized dashboard layout.  

---

## 📷 Dashboard Screenshots  

### Dashboard Overview  
![Dashboard Overview City1](./images/Screenshot%202025-08-29%20085347.png) 

![Dashboard Overview City2](./images/Screenshot%202025-08-29%20100729.png) 
 

✨ Built with **Power BI | WeatherAPI | Power Query**  
