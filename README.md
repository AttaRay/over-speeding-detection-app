# SmartStart Speed Checker

A React Native mobile application built with Expo that monitors vehicle speed in real-time using GPS tracking and provides overspeed warnings with audio alerts.

## � Features

- **Real-time GPS Speed Monitoring**: Tracks your vehicle's speed every 10 seconds using high-accuracy GPS
- **Customizable Speed Limits**: Set your own speed limit (default: 50 km/h) since we couldn't integrate with road speed limit APIs
- **Audio Overspeed Warnings**: Plays warning sounds when speed exceeds the set limit
- **Speed Logs**: Maintains a detailed log of speed, distance, and overspeed incidents
- **PDF Export**: Download speed logs as PDF for record-keeping
- **GPS Noise Filtering**: Intelligent filtering to distinguish actual movement from GPS drift

## 🚀 Getting Started

### Prerequisites

- Node.js (v20.19.4 or higher)
- Expo CLI
- iOS device with Expo Go app OR Android device with Expo Go app
- Location permissions enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/smartstart-speed-checker.git
   cd smartstart-speed-checker
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npx expo start
   ```

4. **Run on your device**
   - Scan the QR code with Expo Go (Android) or Camera app (iOS)
   - Or press `a` for Android emulator, `i` for iOS simulator, `w` for web

## 🔧 Configuration

### Speed Limit Settings
Since we couldn't integrate with road speed limit APIs, the app uses a default speed limit of 50 km/h. You can customize this in the welcome screen:

1. Open the app
2. On the welcome screen, enter your desired speed limit
3. The app will use this limit for overspeed detection

### Audio Settings
- Warning sounds play automatically when overspeeding
- Sounds are looped until speed drops below the limit
- No additional configuration required

## 📊 How It Works

### GPS Tracking
- Uses `expo-location` with highest accuracy settings
- Takes GPS readings every 10 seconds
- Calculates distance using the Haversine formula
- Computes speed: `speed = distance / time`

### Speed Calculation
```javascript
// Distance calculation between two GPS points
const distance = haversine(startPoint, endPoint, { unit: 'km' });

// Speed calculation (distance over 10 seconds)
const speed = distance / (10 / 3600); // km/h
```

### GPS Noise Filtering
The app filters out GPS noise and drift by:
- Ignoring movements smaller than 5 meters for sound alerts
- Logging all movements but showing precision to 6 decimal places
- Distinguishing between actual movement and GPS precision variations

### Overspeed Detection
- Compares calculated speed with user-defined limit
- Triggers audio warning for sustained overspeed (>5m movement + over limit)
- Logs all overspeed incidents with timestamps

## 📱 App Structure

```
app/
├── (tabs)/
│   ├── index.js                 # Main navigation
│   └── screens/
│       ├── WelcomeScreen.js     # User input for driver details
│       ├── HomeScreen.js        # App home/menu
│       ├── CheckerScreen.js     # Main speed monitoring screen
│       └── warning.mp3          # Audio alert file
├── components/                  # Reusable UI components
├── constants/                   # App constants and colors
└── assets/                      # Images, fonts, and audio files
```

## 🛠️ Technologies Used

- **React Native 0.81.4** - Mobile app framework
- **Expo SDK 54** - Development platform
- **expo-location** - GPS/location services
- **expo-av** - Audio playback for warnings
- **expo-print** - PDF generation for logs
- **haversine** - GPS distance calculations
- **TypeScript** - Type safety

## 📋 Usage Instructions

### Starting a Session
1. **Enter Driver Information**
   - Driver name
   - Car number
   - Driver gender
   - Custom speed limit (or use default 50 km/h)

2. **Begin Monitoring**
   - Grant location permissions when prompted
   - The app will start GPS tracking automatically
   - Speed readings update every 10 seconds

3. **Monitor Speed**
   - View real-time speed display
   - Check speed logs for historical data
   - Audio warnings play automatically when overspeeding

4. **End Session**
   - Tap "End Session" to stop monitoring
   - Download PDF logs for record-keeping
   - Exit to main menu

### Understanding Speed Logs
- **Distance**: GPS distance traveled in 10 seconds (km)
- **Speed**: Calculated speed (km/h)
- **Overspeed**: Yes/No indicator if speed exceeded limit
- Very small distances (0.000001 km) indicate GPS precision, not actual movement

## ⚠️ Limitations & Known Issues

### Speed Limit Integration
- **No real-time road speed limits**: We couldn't integrate with mapping APIs for automatic speed limit detection
- **Manual input required**: Users must set their own speed limits
- **Default fallback**: 50 km/h default when no custom limit is set

### GPS Accuracy
- **Indoor use**: GPS accuracy reduced indoors or under cover
- **Signal interference**: Tall buildings or tunnels may affect readings
- **Cold start**: First GPS reading may take longer to acquire

### Device Compatibility
- **iOS requirements**: iOS 15.1 or higher
- **Android requirements**: Android API 24 or higher
- **Background processing**: May be limited by device power management

## 🔒 Privacy & Permissions

The app requires:
- **Location (When in Use)**: For GPS speed tracking
- **Audio**: For overspeed warning sounds
- **Storage**: For PDF log export

**Privacy Notes:**
- GPS data is processed locally on device
- No location data is transmitted to external servers
- Logs are stored locally and exported only when user chooses

## 🚧 Future Enhancements

- [ ] Integration with mapping APIs for automatic speed limit detection
- [ ] Background monitoring capabilities
- [ ] Cloud sync for logs across devices
- [ ] Advanced analytics and reporting
- [ ] Multiple vehicle profiles
- [ ] Speed limit database integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Expo team for the excellent development platform
- React Native community for comprehensive documentation
- Contributors who helped with testing and feedback

## 📞 Support

If you encounter any issues or have questions:
1. Check the [Issues](https://github.com/yourusername/smartstart-speed-checker/issues) page
2. Create a new issue with detailed description
3. Include device info, OS version, and steps to reproduce

---

**Note**: This app is designed for monitoring purposes and should not be used as the sole speed measurement tool for legal or official purposes. Always follow local traffic laws and speed limits.
