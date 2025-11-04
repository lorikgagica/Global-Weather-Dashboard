# 🌍 Global Weather Dashboard (Python CLI Tool)

A command-line dashboard for viewing and comparing live weather data around the world! Quickly check the current weather for any city, plot temperature trends, and compare temperatures across cities visually.

---

## ✨ Features

- **Live weather data for any city** (OpenWeatherMap API)
- **View temperature, description, humidity, and wind speed**
- **Plot temperature trends** for days/cities
- **Compare several cities** side by side with a bar chart
- **Menu-driven CLI interface**: select actions interactively

---

## 🚀 How to Run

1. **Install Python** (requires Python 3)
2. **Install dependencies:**
    ```
    pip install requests matplotlib
    ```
3. **Get a free API key from [OpenWeatherMap](https://openweathermap.org/appid)**
   - Replace `APIKEY = "..."` in the script with your actual key
4. **Save as `global.py`**
5. **Run the script from terminal:**
    ```
    python global.py
    ```
6. **Choose an option** from the menu:
   - View the weather for a city
   - Compare weather for multiple cities
   - Exit

---

## 🧑‍💻 Usage Example

Welcome to the Global Weather Dashboard!

View Weather for a City

Compare Weather for Multiple Cities

Exit
Choose an option: 1
Enter the city name: Berlin
City: Berlin
Temperature: 12°C
Weather: Light Rain
Humidity: 81%
Wind Speed: 3.6 m/s

Choose an option: 2
Enter city names separated by commas: Paris, Tokyo, Cairo
[Bar chart pops up comparing their temperatures]

---

## 🗂️ How It Works

- **Fetches live weather** using OpenWeatherMap API (JSON)
- **Displays main metrics**: city, temperature, weather description, humidity, wind speed
- **Bar chart** compares temperature across multiple cities
- **Trend line chart** plots temperatures over days

---

## 📄 License

MIT License — free for learning, teaching, and tinkering.

---

A simple Python starter for exploring the world’s weather—right from your terminal!
