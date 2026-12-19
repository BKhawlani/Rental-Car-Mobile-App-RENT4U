# Rent4U — Car Rental Mobile App

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-252525?style=for-the-badge)

A Flutter-based car rental mobile application that brings vehicle discovery, rental booking, and account management into a unified mobile experience.

---

## Application Preview

![Rent4U Application Preview](assets/images/image1.jpeg)

*Home Screen · Vehicle Catalog · Car Details · Booking Confirmation*

---

## Overview

Rent4U is a mobile application designed to simplify the car rental experience. Users can browse vehicles, explore specifications, save their favorite cars, select rental dates and locations, and review rental costs before confirming a booking.

The application integrates Flutter with Firebase services and a REST API to manage authentication, user profiles, vehicle inventory, and rental bookings.

---

## Key Features

| Feature | Description |
| :--- | :--- |
| Vehicle Discovery | Browse and search vehicles by category, brand, or model. |
| Vehicle Details | Explore vehicle specifications, images, features, and rental prices. |
| Rental Booking | Select rental dates, pickup and drop-off cities, and driver options. |
| Booking Management | View personal bookings and request cancellations. |
| Favorites | Save and manage preferred vehicles. |
| Authentication | Email/password authentication, Google Sign-In, and password reset. |
| User Profile | Manage personal information and profile pictures. |
| Localization | English, Arabic, and Turkish language resources. |
| Google Maps | View the company location through integrated maps. |

### Vehicle Categories

- Sedan
- SUV
- Hatchback
- Pickup
- Luxury
- Electric
- Sports Car

---

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Flutter | Cross-platform application framework |
| Dart | Programming language |
| Firebase Authentication | User authentication |
| Cloud Firestore | User profiles, bookings, and favorites |
| Firebase Storage | Profile image storage |
| MockAPI | Vehicle inventory and availability |
| REST API / HTTP | Data communication |
| Google Maps | Location services |
| Easy Localization | Multilingual support |
| Google Fonts | Application typography |
| Shared Preferences | Local preferences |

---

## System Architecture

The application follows a screen-based Flutter architecture, integrating Firebase services and REST API endpoints.

```mermaid
flowchart TD
    A["Rent4U Flutter Application"]
    A --> B["Firebase Authentication"]
    A --> C["Cloud Firestore"]
    A --> D["Firebase Storage"]
    A --> E["REST API / MockAPI"]
    A --> F["Google Maps"]

    B --> G["User Authentication"]
    C --> H["User Profiles"]
    C --> I["Bookings"]
    C --> J["Favorites"]
    D --> K["Profile Images"]
    E --> L["Vehicle Inventory"]
    F --> M["Company Location"]
```

---

## Rental Workflow

```mermaid
flowchart TD
    A["Browse Vehicles"] --> B["View Vehicle Details"]
    B --> C["Select Rental Dates and Cities"]
    C --> D["Choose Driver Option"]
    D --> E["Review Rental Cost"]
    E --> F["Confirm Booking"]
    F --> G["View My Bookings"]
```

---

## Data Model

| Service | Resource | Purpose |
| :--- | :--- | :--- |
| Firestore | `users/{uid}` | User profiles |
| Firestore | `CarBooking` | Rental bookings |
| Firestore | `FavoriteCar` | Favorite vehicles |
| Firebase Storage | `profile_pictures/` | Profile images |
| REST API | `/cars` | Vehicle catalog |
| REST API | `/cars/{id}` | Vehicle availability |

The vehicle data model is defined in [`car.dart`](lib/utilities/car.dart).

---

## Project Structure

```text
Rent4U/
│
├── lib/
│   ├── main.dart
│   ├── screen/
│   │   └── Categories/
│   ├── Drawer_Screens/
│   └── utilities/
│
├── assets/
│   ├── images/
│   ├── translation/
│   └── videos/
│
├── android/
├── ios/
├── test/
├── pubspec.yaml
└── README.md
```

| Directory | Description |
| :--- | :--- |
| `lib/screen/` | Application screens and navigation |
| `lib/screen/Categories/` | Vehicle category screens |
| `lib/Drawer_Screens/` | Profile, settings, bookings, and favorites |
| `lib/utilities/` | Data models and utilities |
| `assets/images/` | Application images and graphics |
| `assets/translation/` | Localization resources |
| `assets/videos/` | Application video content |

---

## Getting Started

### Prerequisites

- Flutter SDK and compatible Dart SDK
- Android Studio or Visual Studio Code
- Android SDK and emulator
- Firebase development project
- MockAPI development endpoint
- Restricted Google Maps API key

### 1. Clone the Repository

```bash
git clone https://github.com/BKhawlani/Rental-Car-Mobile-App-RENT4U.git
```

Open the downloaded project directory.

### 2. Check the Flutter Environment

```bash
flutter doctor
```

### 3. Configure Firebase

Create a dedicated Firebase development project and configure:

- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Google Sign-In
- Authenticated, owner-scoped security rules

Add your Firebase Android configuration file to:

```text
android/app/google-services.json
```

### 4. Configure External Services

Replace the existing MockAPI endpoint with your development endpoint.

Configure a restricted Google Maps API key in:

```text
android/app/src/main/AndroidManifest.xml
```

### 5. Install Dependencies

Resolve the SDK constraints and dependency compatibility before running:

```bash
flutter pub get
```

### 6. Run the Application

```bash
flutter run
```

### 7. Build Android APK

After resolving build compatibility and configuring release signing:

```bash
flutter build apk --release
```

---

## Localization

The application includes localization resources for:

| Language | Locale |
| :--- | :--- |
| English | `en-US` |
| Arabic | `ar-YE` |
| Turkish | `tr-TR` |

Translation resources are located in:

```text
assets/translation/
```

---

## Project Status

Rent4U is a development prototype intended to demonstrate mobile application development, Firebase integration, REST API communication, and rental workflows.

Production use requires additional security, booking consistency, dependency compatibility, and testing improvements.

---

## Author

**Bashar Alkhawlani**

Software Developer

[![GitHub](https://img.shields.io/badge/GitHub-BKhawlani-181717?style=for-the-badge&logo=github)](https://github.com/BKhawlani)

---

## License

No open-source license has been specified for this project.
