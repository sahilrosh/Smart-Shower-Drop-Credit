# Smart Shower - Drop Credit

A Flutter mobile app that helps users track water usage, earn rewards for conservation, and contribute to environmental sustainability.

## Features

### 🔐 Authentication
- Firebase Authentication with email/password
- User registration and login
- Secure user profile management

### 📊 Dashboard
- Real-time water usage tracking
- Color-coded indicators (Green/Yellow/Red) based on budget usage
- Drop Credits display and management
- Quick stats and tips

### 📈 Usage History
- Interactive charts showing daily/weekly water consumption
- Usage analytics and trends
- Comparison with daily budget
- Daily breakdown with session details

### 🎁 Drop Credits & Rewards
- Earn credits for water conservation
- Redeem credits for water bill discounts
- Donate credits to water conservation NGOs
- Achievement system with badges and milestones

### ⚙️ Settings
- Customizable daily water budget
- Profile management
- App preferences (notifications, theme)
- Data export functionality

### 🎮 Gamification
- Achievement badges for milestones
- Progress tracking
- Water-saving challenges
- Social sharing capabilities

## Tech Stack

- **Frontend**: Flutter (Dart)
- **Backend**: Firebase (Authentication, Firestore)
- **State Management**: Provider
- **Charts**: fl_chart
- **UI**: Material Design 3 with custom eco-friendly theme
- **Platforms**: Android & iOS

## Project Structure

```
lib/
├── models/                 # Data models
│   ├── user_model.dart
│   ├── water_usage_model.dart
│   └── credit_model.dart
├── providers/              # State management
│   ├── auth_provider.dart
│   ├── water_usage_provider.dart
│   └── credits_provider.dart
├── screens/                # UI screens
│   ├── auth/              # Authentication screens
│   ├── home/              # Dashboard and widgets
│   ├── usage_history/     # Usage analytics
│   ├── credits/           # Credits and rewards
│   └── settings/          # App settings
├── utils/                  # Utilities and themes
│   └── app_theme.dart
└── main.dart              # App entry point
```

## Setup Instructions

### Prerequisites
- Flutter SDK (3.0.0 or higher)
- Dart SDK
- Android Studio / Xcode
- Firebase project

### 1. Clone the Repository
```bash
git clone <repository-url>
cd "Smart Shower – Drop Credit"
```

### 2. Install Dependencies
```bash
flutter pub get
```

### 3. Firebase Setup

#### Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project named "smart-shower-drop-credit"
3. Enable Authentication and Firestore Database

#### Configure Authentication
1. In Firebase Console, go to Authentication > Sign-in method
2. Enable Email/Password authentication

#### Configure Firestore
1. Go to Firestore Database
2. Create database in production mode
3. Set up security rules (see below)

#### Update Firebase Configuration
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize: `firebase init`
4. Update `lib/firebase_options.dart` with your project credentials

### 4. Run the App
```bash
# For Android
flutter run

# For iOS
flutter run -d ios
```

## Firebase Security Rules

### Firestore Rules
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Water usage data
    match /water_usage/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    // Credit transactions
    match /credit_transactions/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    // Achievements
    match /achievements/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
  }
}
```

## Key Features Implementation

### Water Usage Simulation
The app includes a mock IoT data simulation system that generates random water usage data every 5 seconds. This can be easily replaced with real ESP32 sensor data by:

1. Replacing the `startSimulation()` method in `WaterUsageProvider`
2. Adding ESP32 API endpoints
3. Implementing real-time data streaming

### Credits System
- Users earn credits for staying under their daily water budget
- Credits can be redeemed for water bill discounts (5% per 100 credits)
- Credits can be donated to water conservation NGOs
- Achievement system rewards users with additional credits

### Gamification Elements
- **First Drop**: Complete first water tracking session
- **Water Saver**: Stay under budget for 7 consecutive days
- **Eco Warrior**: Save 100 liters of water
- **Budget Master**: Stay under budget for 30 days
- **Conservation Hero**: Save 500 liters of water

## Customization

### Theme Customization
The app uses a custom eco-friendly theme defined in `lib/utils/app_theme.dart`. You can customize:
- Color palette
- Typography
- Component styles
- Spacing and sizing

### Adding New Features
1. **New Screens**: Add to appropriate folder in `lib/screens/`
2. **New Providers**: Add to `lib/providers/` for state management
3. **New Models**: Add to `lib/models/` for data structures
4. **New Widgets**: Add reusable components to respective screen folders

## Future Enhancements

### IoT Integration
- ESP32 water flow sensor integration
- Real-time data streaming
- Hardware connectivity management
- Offline data synchronization

### Advanced Features
- Family member management
- Water usage predictions using AI
- Social features and leaderboards
- Integration with smart home systems
- Push notifications for usage alerts

### Analytics
- Advanced usage analytics
- Water conservation impact metrics
- Environmental footprint tracking
- Personalized recommendations

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Email: support@smartshower.app
- Website: www.smartshower.app

---

Made with 💧 for water conservation
# Smart-Shower-Drop-Credit
