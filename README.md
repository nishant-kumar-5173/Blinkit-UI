# Blinkit Clone App

A modern Flutter-based Blinkit UI Clone built using the latest Flutter and Dart versions.
This project recreates the Blinkit grocery delivery app interface with multiple screens, bottom navigation, reusable widgets, and responsive UI components.

---

# Features

* Splash Screen
* Login Screen
* Home Screen
* Cart Screen
* Category Screen
* Print Store Screen
* Bottom Navigation Bar
* Reusable UI Helper Widgets
* Material Design UI
* Flutter Latest Version Support
* Updated Gradle & Kotlin Configuration

---

# Tech Stack

* Flutter
* Dart
* Material UI
* Android Studio / VS Code

---

# Project Structure

```plaintext
lib/
│
├── domain/
│   └── constants/
│       └── appcolors.dart
│
├── repository/
│   ├── screens/
│   │   ├── splash/
│   │   ├── login/
│   │   ├── home/
│   │   ├── cart/
│   │   ├── category/
│   │   ├── print/
│   │   └── bottomnav/
│   │
│   └── widgets/
│       └── uihelper.dart
│
└── main.dart
```

---

# Screens Included

## Splash Screen

* App launch animation screen

## Login Screen

* Blinkit styled login UI

## Home Screen

* Grocery items
* Diwali offers
* Product categories

## Cart Screen

* Reorder section
* Bestseller products

## Category Screen

* Grocery & Kitchen
* Snacks & Drinks
* Household Essentials

## Print Screen

* Document printing UI
* Upload files section

---

# Getting Started

## Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Blinkit-UI.git
```

---

## Navigate to Project

```bash
cd Blinkit-UI
```

---

## Install Dependencies

```bash
flutter pub get
```

---

## Run the App

```bash
flutter run
```

---

# Flutter Version

Recommended Flutter Version:

```bash
Flutter 3.35+
Dart 3.9+
```

---

# Android Configuration Updated

This project has been updated for:

* Latest Gradle
* Latest Kotlin
* Latest Android Gradle Plugin
* Material 3 compatible Flutter setup

---

# Assets

Make sure all images are added inside:

```plaintext
assets/images/
```

And declared properly inside `pubspec.yaml`.

Example:

```yaml
flutter:
  uses-material-design: true

  assets:
    - assets/images/
```

---

# Future Improvements

* Firebase Authentication
* API Integration
* Product Backend
* Payment Gateway
* Dark Mode
* State Management (Bloc / Provider)
* Responsive Tablet UI

---

# Author

Nishant Kumar

GitHub: `nishant-kumar-5173`

