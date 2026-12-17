# Weather App (Java Swing)

A desktop weather application built with **Java Swing** that fetches real-time weather data using the [Open-Meteo API](https://open-meteo.com/). It features a clean graphical interface, dynamic background color transitions based on weather conditions, and custom weather icons.

## Features

- **Real-Time Weather Data**: Fetches current temperature (°C), weather condition, humidity (%), and windspeed (km/h) for any city worldwide.
- **Geocoding Support**: Converts city/location names into geographic coordinates using the Open-Meteo Geocoding API.
- **Dynamic UI Themes**: Smoothly animates the background and text colors based on live conditions:
  - **Rain / High-Humidity Cloudy (>90%)**: Dark slate (`#36332F`) with white text
  - **Freezing Temperatures (< 0°C)**: White (`#FFFFFF`) with black text
  - **Default / Clear / Mild**: Sky blue (`#0078d7`) with white text
- **Weather Condition Icons**: Displays matching icons for Clear, Cloudy, Rain, and Snow conditions.
- **Automatic Timezone Detection**: Uses the system's default timezone for accurate hourly humidity matching.

## Tech Stack

- **Language**: Java (JDK 14+ recommended for switch expressions)
- **GUI Framework**: Java Swing (Nimbus Look and Feel)
- **API**: [Open-Meteo Weather & Geocoding API](https://open-meteo.com/) (no API key required)
- **JSON Parsing**: `json-simple` (`org.json.simple`)

## Project Structure

```text
WeatherApp/
├── src/
│   ├── assets/
│   │   ├── clear.png
│   │   ├── cloudy.png
│   │   ├── rain.png
│   │   ├── search.png
│   │   └── snow.png
│   ├── AppLauncher.java
│   ├── WeatherApp.java
│   └── WeatherAppGui.java
└── README.md
```

## Prerequisites

- **Java Development Kit (JDK) 14 or higher**
- **`json-simple` library** (`json-simple-1.1.1.jar`) added to your project's classpath
- **Icon assets** placed in `src/assets/` (`search.png`, `clear.png`, `cloudy.png`, `rain.png`, `snow.png`)

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
   ```

2. **Add the `json-simple` JAR**
   - Download `json-simple-1.1.1.jar` from [Maven Central](https://repo1.maven.org/maven2/com/googlecode/json-simple/json-simple/1.1.1/json-simple-1.1.1.jar) and place it in a `lib/` folder (or add it via your IDE's project structure / build path).

3. **Compile and Run**
   - **Using the terminal (Linux/macOS):**
     ```bash
     javac -cp "lib/json-simple-1.1.1.jar" -d out src/*.java
     java -cp "out:lib/json-simple-1.1.1.jar" AppLauncher
     ```
   - **Using the terminal (Windows):**
     ```bash
     javac -cp "lib\json-simple-1.1.1.jar" -d out src\*.java
     java -cp "out;lib\json-simple-1.1.1.jar" AppLauncher
     ```
   - **Using an IDE (IntelliJ IDEA / Eclipse / VS Code):**
     Open the project, ensure `json-simple-1.1.1.jar` is added as an external library, and run `AppLauncher.java`.

> **Note:** Run the application from the project root directory so relative paths like `src/assets/cloudy.png` resolve correctly.

## Usage

1. Launch the application.
2. Type a city or location name into the search bar at the top.
3. Click the search button.
4. View the current temperature, weather condition, humidity, and windspeed—along with the animated theme transition.

## Note on Code

- In `WeatherApp.java`, make sure the first line uses lowercase `import java.io.IOException;` (not `Import`).

## Developers

- **Abida Sultana Fariha 232-115-196**
- **Pragga Paramita Das Arpita 252-115-186**
- **Sazeda Akter Neoma 252-115-152**

  ##Contributor
Abida Sultana Fariha
  

## License

This project is open source and available under the [MIT License](LICENSE).
