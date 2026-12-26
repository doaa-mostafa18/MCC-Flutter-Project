🛍️ My Store – Flutter Final Project

MCC Flutter Final Project | Track A

My Store is a Flutter-based Store Catalog application that allows users to create accounts, log in, browse product categories, explore products, and view detailed product information.

The project focuses on practicing Flutter fundamentals, clean code organization, State Management, Firebase integration, and working with REST APIs.

✨ Features

🔐 Authentication

- User Registration with Name, Phone, Email, and Password.
- Login using Email and Password.
- Logout functionality.
- Authentication state management.
- User session restoration.

🛒 Store Catalog

- Fetch product categories from DummyJSON API.
- Browse products by category.
- View product details.
- Display product images, prices, ratings, and descriptions.

👤 User Profile

- Store user information in Cloud Firestore.
- Retrieve and display user profile details.
- Secure user-specific Firestore access.

⚡ State Management

- Provider using ChangeNotifier.
- Separate Authentication and Store Providers.
- Loading, Success, and Error states.
- Future, Async, and Await for asynchronous operations.
- Error handling and retry functionality.

🛠️ Technologies & Tools

- Flutter & Dart – Mobile App Development.
- Provider – State Management.
- Firebase Authentication – User Authentication.
- Cloud Firestore – User Profile Storage.
- DummyJSON API – Product and Category Data.
- HTTP – API Requests.
- JSON – Data Parsing.

🏗️ Project Architecture

The project follows a structured architecture with separated responsibilities:

lib/
│
├── models/
│   └── models.dart
│
├── providers/
│   ├── auth_provider.dart
│   ├── store_provider.dart
│   └── async_value.dart
│
├── services/
│   ├── auth_service.dart
│   ├── firestore_service.dart
│   └── api_service.dart
│
├── screens/
│   ├── login_screen.dart
│   ├── register_screen.dart
│   ├── home_screen.dart
│   ├── items_screen.dart
│   ├── details_screen.dart
│   └── profile_screen.dart
│
├── widgets/
│   └── widgets.dart
│
├── firebase_options.dart
└── main.dart

🚀 Getting Started

Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio or VS Code
- Firebase Account

Installation

1. Clone the repository:

git clone YOUR_REPOSITORY_URL

2. Navigate to the project directory:

cd store_catalog

3. Get dependencies:

flutter pub get

4. Configure Firebase:

- Create a Firebase project.
- Enable Email/Password Authentication.
- Create a Cloud Firestore database.
- Configure Firebase using FlutterFire CLI:

flutterfire configure

5. Add Internet permission in AndroidManifest.xml:

<uses-permission android:name="android.permission.INTERNET"/>

6. Run the application:

flutter run

📦 Build APK

To generate a release APK:

flutter build apk --release

🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building Flutter applications using Dart.
- Implementing State Management with Provider.
- Understanding ChangeNotifier, notifyListeners(), read(), and watch().
- Working with Firebase Authentication and Cloud Firestore.
- Integrating REST APIs and parsing JSON responses.
- Handling asynchronous operations using Future, async, and await.
- Organizing application code into Models, Providers, Services, Screens, and Widgets.

---

This project is an important milestone in my Flutter and Mobile Application Development learning journey. More projects and improvements coming soon! 🚀
