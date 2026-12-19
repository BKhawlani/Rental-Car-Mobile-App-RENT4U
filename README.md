<div align="center">
  <img src="assets/images/app_icon.png" alt="Rent4U app icon" width="120">Rent4U
  A Flutter mobile application for discovering and renting cars.

  Flutter · Dart · Firebase · REST API · Google Maps

  Features · Architecture · Getting started · Project structure · Application preview
</div>Overview
Rent4U brings vehicle discovery, rental booking, and account management into one mobile experience. Users can explore a categorized car catalog, compare vehicle specifications, save favorites, choose pickup and drop-off dates and cities, and review the estimated rental total before submitting a booking.

The application uses Flutter for its interface, Firebase for authentication and user-related data, and a REST API (currently MockAPI) for the vehicle inventory.
Project status: Development prototype. The current implementation is intended for demonstration and further development, not production rentals or use with real customer credentials.

Application preview
<div align="center">
  <img src="docs/images/app-preview.webp" alt="Rent4U home, vehicle catalog, car details and booking confirmation screens" width="100%">
</div>Home screen · Vehicle catalog · Car details · Booking confirmation
Features
Area	Functionality
Vehicle discovery	Browse cars by category; search by brand or model; view popular models and availability.
Vehicle details	Explore specifications, features, descriptions, images, and daily rental prices.
Rental booking	Select a vehicle, pickup/drop-off cities and dates; calculate rental duration and total price; optionally request a driver.
Booking management	View and request cancellation of personal bookings.
Favorites	Save and remove preferred vehicles.
Authentication	Email/password registration and sign-in, Google sign-in, and password reset.
Account management	Edit profile details and upload a profile photo; change password and request account deletion.
Company information	About Us page with video content and Google Maps integration.
Localization	Language switching with English, Turkish, and Arabic translation resources. Translation completeness varies; French, Spanish, and German are listed in the UI but their resources are not included.
Vehicle categories: Sedan, SUV, Hatchback, Pickup, Luxury, Electric, and Sports Car.

No online payment gateway is implemented in the current version.
Rental journey
```mermaid
flowchart LR
    A[Browse cars] --> B[Vehicle details]
    B --> C[Select cities and dates]
    C --> D[Review price and driver option]
    D --> E[Submit booking]
    E --> F[View my bookings]
```
Technology stack
Technology	Purpose
Flutter & Dart	Mobile app and user interface
Firebase Authentication	Identity and sign-in
Cloud Firestore	User profiles, bookings, and favorites
Firebase Storage	Profile picture uploads
MockAPI / HTTP	Vehicle catalog and availability updates
Google Maps for Flutter	Company location
Easy Localization	JSON-based localization
Google Fonts	Typography
Shared Preferences	Local preferences
Architecture
Rent4U currently follows a screen-based Flutter structure. Stateful widgets handle screen state and interact directly with Firebase and the REST API.
```mermaid
flowchart TD
    App["Flutter application"] --> Auth["Firebase Authentication"]
    App --> DB["Cloud Firestore"]
    App --> Storage["Firebase Storage"]
    App --> API["MockAPI REST endpoint"]
    App --> Maps["Google Maps"]
    App --> Local["Local preferences and translation assets"]
    DB --> Users["users"]
    DB --> Bookings["CarBooking"]
    DB --> Favorites["FavoriteCar"]
    API --> Catalog["Cars and availability"]
    Storage --> Photos["profile_pictures"]
```
Data model
Service	Resource	Purpose
Firestore	users/{uid}	User profile metadata
Firestore	CarBooking	Booking records, dates, cities, and pricing
Firestore	FavoriteCar	User-to-vehicle favorites
Firebase Storage	profile_pictures/{uid}.jpg	Profile images
REST API	/cars	Vehicle catalog
REST API	/cars/{id}	Vehicle availability updates
The vehicle model is defined in [car.dart](lib/utilities/car.dart). Booking creation and availability changes are currently performed as separate operations across two services; they are not an atomic reservation transaction.
Project structure
lib/
├── main.dart                    # App initialization and localization
├── screen/
│   ├── welcome_page.dart        # Welcome and entry screen
│   ├── signin_page.dart         # Sign-in and password reset
│   ├── signup_page.dart         # Registration
│   ├── navigator.dart           # Main navigation
│   ├── home_page.dart           # Vehicle discovery
│   ├── CarDetails.dart          # Vehicle information and favorites
│   ├── Categories/              # Category-specific vehicle views
│   ├── booking.dart             # Rental selection
│   ├── confirm_Booking.dart     # Price calculation and confirmation
│   └── thank.dart               # Booking completion screen
├── Drawer_Screens/
│   ├── mycars.dart              # Personal bookings
│   ├── myFavorite.dart          # Saved vehicles
│   ├── profileScreen.dart       # User profile
│   ├── Setting.dart             # Account and language settings
│   ├── Privacy.dart             # Privacy information
│   └── aboutUs.dart             # Company information
└── utilities/
    └── car.dart                 # Vehicle data model

assets/
├── images/                      # App graphics
├── translation/                 # Localization JSON files
└── videos/                      # Bundled company video

android/                         # Android platform project
ios/                             # iOS platform project
test/                            # Flutter test directory
pubspec.yaml                     # Dependencies and asset declarations
Additional desktop and web scaffolding is present, but platform compatibility has not been established.
Getting started
The following is a development setup guide. The current repository snapshot needs dependency and configuration fixes before a clean build can be guaranteed.
Prerequisites
- Flutter SDK and compatible Dart SDK. The committed lockfile requires Dart 3.7 or newer (below Dart 4) and Flutter 3.27 or newer; the SDK declaration in pubspec.yaml must be reconciled with it.
- Android Studio, Android SDK and the configured Android NDK, or a compatible Flutter Android toolchain.
- An Android emulator or physical test device (Android minimum SDK 23).
- A dedicated Firebase development project.
- A test vehicle REST API and restricted Google Maps API key.
1. Open the project
Clone or download this repository and open its root directory (the directory containing pubspec.yaml).

Check the local Flutter toolchain:
flutter --version
flutter doctor
Before installing dependencies, resolve the Dart SDK constraint mismatch and declare the directly imported http and path_provider packages in pubspec.yaml. Reconcile dependencies with the selected Flutter release instead of blindly upgrading every package.
2. Configure development services
Firebase
1. Create an isolated development Firebase project and register an Android application using the current application ID, com.example.rental_car_project, or update the ID consistently throughout the project.
2. Enable Email/Password and Google authentication; configure the required app signing fingerprints for Google sign-in.
3. Configure Firestore and Storage with authenticated, owner-scoped access rules. Do not use public read/write rules.
4. Use your own project's Android configuration in android/app/google-services.json. Do not connect to the original project's live data.
5. For iOS, generate and integrate the required Firebase platform configuration before attempting an iOS build.
Vehicle API

The current source contains a hard-coded MockAPI endpoint in multiple screens. Replace those references with your own isolated test endpoint. A centralized API client and environment-based endpoint configuration are planned improvements.

Your test API should provide car list reads and availability updates compatible with the existing vehicle model.

Google Maps

Configure a restricted development key for the Maps SDK and use it in the Android Maps configuration in android/app/src/main/AndroidManifest.xml. Do not distribute unrestricted keys. Complete iOS-specific Maps configuration before testing on iOS.
3. Install dependencies and run
After completing the fixes and services above, run the following from the project root:
flutter pub get
flutter analyze
flutter run
To build an Android APK after configuring release signing:
flutter build apk --release
4. Testing
flutter test
The included widget test is the original Flutter counter template and must be replaced with application-specific tests. A passing test suite and successful mobile build are not claimed for the current snapshot.
Localization
Translation resources are located in [assets/translation](assets/translation/).
Language	Locale	Status
English	en-US	Partial resource file
Turkish	tr-TR	Resource file available; completeness not runtime-verified
Arabic	ar-YE	Resource file available; completeness and RTL not runtime-verified
French	fr-FR	Resource file missing
Spanish	es-ES	Resource file missing
German	de-GER (current code)	Resource file missing; locale identifier needs correction
The currently configured fallback locale is Turkish.
Author
Bashar Alkhawlani — Developer
License
No license file is included in the reviewed repository snapshot. A license should be selected by the copyright owner before distributing the repository for reuse.
