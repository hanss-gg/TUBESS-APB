# VoxSight Device Tracker (tubess_apb)

A Flutter application for real-time device tracking using Google Maps.

## 🚀 Features
- **Real-time Map**: Visualize device locations on an interactive map.
- **Movement Simulation**: Simulate device movement to test tracking logic.
- **Location History**: View a detailed log of past locations with timestamps.
- **Reverse Geocoding**: Automatically converts coordinates into readable addresses.

## 🛠️ Setup Instructions

### 1. Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (version ^3.11.0)
- [Google Maps API Key](https://developers.google.com/maps/documentation/android-sdk/get-api-key)

### 2. Clone the Project
```bash
git clone https://github.com/hanss-gg/TUBESS-APB.git
cd TUBESS-APB
```

### 3. Install Dependencies
```bash
flutter pub get
```

### 4. Configuration
The Google Maps API key is currently hardcoded for Android in `android/app/src/main/AndroidManifest.xml`. 

To run on **iOS**, you need to:
1. Open `ios/Runner/AppDelegate.swift`.
2. Import `GoogleMaps`.
3. Add `GMSServices.provideAPIKey("YOUR_KEY")` inside the `application` method.

### 5. Run the App
```bash
flutter run
```

## 📝 Technologies Used
- **Flutter**: UI Framework.
- **Google Maps Flutter**: Mapping integration.
- **Geocoding**: Address lookup service.
