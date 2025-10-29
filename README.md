# Greenhouse Monitoring App

A full-stack application for monitoring and analyzing greenhouse environmental conditions using Flutter and Flask.

## Overview

This project consists of:

1. **Flask Backend** - A Python server providing APIs for sensor data, analytics, and AI-powered recommendations
2. **Flutter Frontend** - A cross-platform app displaying real-time sensor data with a modern Material Design UI

## Features

### Sensor Monitoring
- Real-time monitoring of:
  - Temperature (°C)
  - Humidity (%)
  - CO₂ Levels (ppm)
  - Light Intensity (lux)
  - Air Pressure (hPa)
  - Soil Moisture (%)
  - Air Quality (MQ135)
  - Flammable Gas (MQ2)
  - Carbon Monoxide (MQ7)
  - Flame Detection

### Data Analysis
- Historical data visualization with interactive charts
- Statistical analysis including:
  - Average readings
  - Standard deviation
  - Minimum/Maximum values
  - Trend analysis

### Smart Features
- AI-powered recommendations for optimal conditions
- Automatic status classification (Optimal/Warning/Critical)
- Real-time alerts for abnormal conditions
- IP broadcast for easy device discovery

### UI/UX
- Modern Material Design interface
- Responsive layout for all screen sizes
- Real-time data updates
- Dark mode support
- Interactive sensor cards with detailed views

## Setup

### Prerequisites
- Python 3.8 or higher
- Flutter SDK
- Google Generative AI API key (for AI recommendations)

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd python_backend
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Unix/MacOS:
   source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables:
   Create a `.env` file in the python_backend directory with:
   ```
   ORACLE_APEX_URL=your_apex_url_here
   ORACLE_APEX_POLL_INTERVAL=3
   GEMINI_API_KEY=your_gemini_api_key
   ```

5. Run the Flask server:
   ```bash
   python app.py
   ```
   The server will start on `0.0.0.0:5000` and broadcast its IP address on the local network.

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd flutter_frontend
   ```

2. Install Flutter dependencies:
   ```bash
   flutter pub get
   ```

3. Update API configuration:
   The app will automatically discover the backend server through IP broadcasting. If needed, you can manually set the server URL in:
   - `lib/api_service.dart`
   - `lib/services/analysis_service.dart`
   - `lib/services/ai_analysis_service.dart`
   - `lib/services/apex_data_service.dart`

4. Run the app:
   ```bash
   flutter run
   ```

2. Install Flutter dependencies:
   ```
   flutter pub get
   ```

3. Run the app:
   ```
   flutter run
   ```

## Configuration

The Flutter app connects to the Flask backend using the IP address configured in `api_service.dart`.

## License

[MIT License](LICENSE)