# 🌤️ Weather Forecast Dashboard  

## 📌 Description  
A simple and modern weather web app built using **HTML**, **CSS**, and **JavaScript**.  
It fetches live weather data from the **OpenWeatherMap API** and displays details like temperature, humidity, wind speed, and more.  

When you open the app, it automatically detects your **current location’s weather**. You can also search for any city worldwide.  

---

## 🚀 Features  
✅ Fetches real-time weather data using **OpenWeatherMap API**  
✅ Automatically detects your location’s weather  
✅ Responsive and clean UI  
✅ Displays:
- City name and country  
- Current temperature and condition  
- Feels like temperature  
- Humidity and wind speed  
- Sunrise and sunset times  
✅ Modern gradient and glassmorphism design  

---

## 🛠️ Technologies Used  
- **HTML5**  
- **CSS3**  
- **JavaScript (Fetch API)**  
- **OpenWeatherMap API**

---

## ⚙️ Setup Instructions  

1. **Download or clone** this project folder.  
2. Open `index.html` in your code editor (like VS Code).  
3. In `script.js`, find this line:
   ```javascript
   const apiKey = "YOUR_API_KEY";

4. Replace "YOUR_API_KEY" with your actual key from OpenWeatherMap
5. Save all files and open index.html in your browser.

---

## 📂Folder Structure   
weather-app/
│
├── index.html      # Main page
├── style.css       # Styles and layout
├── script.js       # Fetches API data and handles logic
└── README.md       # Documentation

---

## 🌎 API Reference 

Base URL: 
- https://api.openweathermap.org/data/2.5/weather
Example Request:
-https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric

---

# 💡 Notes

- Make sure you have a stable internet connection to fetch live data.
- Allow location access for automatic weather detection.
- The design is fully responsive and looks great on both desktop and mobile.