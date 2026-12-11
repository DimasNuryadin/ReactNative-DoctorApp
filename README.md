# DoctorApp

A React Native mobile application for doctor consultation, real-time messaging, hospital listings, and health news, powered by Firebase and Redux.

## Features

- **Authentication & Onboarding**: Splash screen, Get Started screen, User Registration, Login, and Profile Photo upload (`react-native-image-picker`).
- **Doctor Discovery**: Home screen with user profile summary, health news (`Good News`), doctor category browsing (`ChooseDoctor`), and detailed doctor profiles (`DoctorProfile`).
- **Real-time Chatting**: Consult with doctors via real-time messaging (`Messages` & `Chatting`) backed by Firebase Realtime Database.
- **Hospitals**: Browse hospital listings (`Hospitals`).
- **User Profile Management**: View and update user profile details (`UserProfile` & `UpdateProfile`) with local persistence via `AsyncStorage`.

## Tech Stack

- **Framework**: React Native `0.69.2` / React `18.0.0`
- **Navigation**: `@react-navigation/native` v6 (`native-stack` & `bottom-tabs`)
- **State Management**: `redux` & `react-redux`
- **Backend / Database**: `firebase` (`8.2.3`) — Authentication & Realtime Database
- **Storage**: `@react-native-async-storage/async-storage`
- **UI & Media**:
  - `react-native-svg` & `react-native-svg-transformer`
  - `react-native-flash-message`
  - `react-native-image-picker`
  - `@react-native-picker/picker`
  - `react-native-safe-area-context` & `react-native-screens`

## Project Structure

```text
src/
├── assets/          # Dummy data, icons (SVG), illustrations, and JSON schemas
├── components/      # Atomic design components (atoms & molecules)
├── config/          # Firebase initialization (src/config/Fire)
├── pages/           # App screens (Splash, GetStarted, Login, Register, Doctor, Messages, Hospitals, Chatting, etc.)
├── redux/           # Redux store configuration
├── router/          # Stack & Bottom Tab navigation setup
├── utils/           # Colors, fonts, date helpers, local storage, flash messages, and form hooks
└── App.js           # Root application component
```

## Getting Started

### Prerequisites

- Node.js & Yarn (or npm)
- React Native CLI development environment (Android Studio / Xcode)
- CocoaPods (for iOS)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ReactNative-DoctorApp
   ```

2. Install JavaScript dependencies:
   ```bash
   yarn install
   ```

3. For iOS, install CocoaPods dependencies:
   ```bash
   cd ios && pod install && cd ..
   ```

### Firebase Configuration

Firebase is configured in `src/config/Fire/index.js`. Update the Firebase project credentials there with your own Firebase Realtime Database and Authentication settings if you are deploying your own instance.

### Running the App

Start the Metro bundler:
```bash
yarn start
```

Run on Android:
```bash
yarn android
```

Run on iOS:
```bash
yarn ios
```

## Available Scripts

- `yarn start` — Start the React Native Metro bundler
- `yarn android` — Build and run the app on Android
- `yarn ios` — Build and run the app on iOS
- `yarn test` — Run Jest tests
- `yarn lint` — Run ESLint across the codebase
