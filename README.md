🌦️ Weather App API

A simple and responsive Weather App built using HTML, CSS, and JavaScript that fetches real-time weather data using the Weather API (e.g., OpenWeatherMap API).

📌 Features

- 🌤 Get current weather by city name  
- 🌡 Display temperature, humidity, and weather description  
- 📍 Real-time data fetched from Weather API  
- 🎨 Clean and responsive user interface  
- 🔍 Error handling for invalid city names

🛠️ Tech Stack

- Frontend: HTML, CSS, JavaScript  
- API Used: [OpenWeatherMap API](https://openweathermap.org/api)


🚀 Live Demo

- Live At - https://dishank12.github.io/weather.github.io/


🧑‍💻 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/weather-app.git
   cd weather-app

2. Open index.html in your browser.

3. Add your API key in the JavaScript file:
  - const apiKey = "YOUR_API_KEY_HERE";


📝 Code Structure

weather-app/
│
├── index.html       # HTML layout
├── style.css        # Styling
└── script.js        # JS logic to fetch weather data


🔑 API Setup

Go to OpenWeatherMap

Sign up and generate your API key

Replace the placeholder key in script.js

const apiKey = "your_api_key_here";


📌 Example API Call

const url = `https://api.openweathermap.org/data/2.5/weather?q=London&appid=${apiKey}&units=metric`;


📄 License

This project is open source and available under the MIT License.

