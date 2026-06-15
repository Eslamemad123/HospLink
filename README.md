# 2M Production

<p align="center">
  <img src="App Screens/home.jpeg" width="900"/>
</p>

## 📱 About The App

**2M Production** is an offline-first inventory and sales management application tailored for plastic manufacturing facilities. The app streamlines the process of tracking live factory production, such as injection molding counts, and synchronizes this data seamlessly with sales records, customer debt, and stock levels through a unified dashboard.

---

## 🎥 Demo

[▶️ Watch the Demo Video Here](#)

---

## 📊 Project Statistics

- **Total Screens:** 10+ Functional Screens
- **Main Features:** Inventory, Sales POS, Production Tracking, Analytics
- **Firebase Services:** Authentication, Cloud Firestore
- **Languages:** Dart (Flutter)
- **Architecture:** Clean Architecture (Feature-Based)
- **State Management:** Flutter Bloc

---

## ✨ Features

### 🔐 Authentication & Onboarding

- **Secure Login:** Firebase-powered authentication system.
- **Intro/Splash:** Smooth onboarding experience.

### 🏠 Dashboard & Analytics

- **Live Inventory Dashboard:** Real-time data streams utilizing Firestore `query.snapshots()`.
- **Profit Tracking:** Comprehensive analytics for monitoring business profitability.
- **Order History:** Detailed logs of past transactions and orders.

### 🛒 Inventory & Production

- **Production Tracking:** Dedicated module for injection sessions and factory outputs.
- **Stock Management:** Seamlessly add and manage product inventory.
- **Product Details:** In-depth view of individual product metrics.

### 💼 Sales & POS

- **Record Sales:** Fast and reliable Point of Sale system.
- **Customer Lifetime Value:** Track ongoing customer debt and transaction history.
- **Atomic Transactions:** Ensures robust data integrity using `firestore.runTransaction` for simultaneous stock and history updates.

### ⚙️ Settings & Localization

- **Bilingual Support:** Full Arabic and English localization via `easy_localization`.
- **Dynamic Theming:** Built-in Dark and Light themes.
- **Offline Resilience:** Graceful network degradation using `Shared Preferences` for offline caching.

---

## 📸 App Screens

### Authentication & Dashboard

<p align="center">
  <img src="App Screens/splash.jpeg" width="200"/>
  <img src="App Screens/Login.jpeg" width="200"/>
  <img src="App Screens/home.jpeg" width="200"/>
</p>

### Inventory & Details

<p align="center">
  <img src="App Screens/productdetails.jpeg" width="200"/>
  <img src="App Screens/addProduct.jpeg" width="200"/>
  <img src="App Screens/injuction.jpeg" width="200"/>
</p>

### Sales & Analytics

<p align="center">
  <img src="App Screens/recordSale.jpeg" width="200"/>
  <img src="App Screens/profits.jpeg" width="200"/>
</p>

### Settings & Theming

<p align="center">
  <img src="App Screens/arabic.jpeg" width="200"/>
  <img src="App Screens/dark0.jpeg" width="200"/>
</p>

---

## 🏗️ Architecture

This project implements **Clean Architecture** with a **Feature-Based** directory structure.

- **Presentation Layer:** UI and State Management (`flutter_bloc`).
- **Domain Layer:** Business logic, entities, and use cases.
- **Data Layer:** Remote/Local data sources and repositories.

This modularity ensures high testability and complete separation of UI components from complex Firebase and caching logic.

---

## 🛠️ Tech Stack

### Core Technologies

- **Framework:** Flutter
- **Language:** Dart
- **Backend:** Firebase (Auth, Cloud Firestore)

### State Management & Architecture

- **State Management:** Flutter Bloc
- **Dependency Injection:** GetIt
- **Navigation:** GoRouter

### Utilities & Tools

- **Functional Programming:** Dartz (`Either<Failure, Type>` for predictable error handling)
- **Local Storage/Cache:** Shared Preferences
- **Localization:** Easy Localization
- **Responsive UI:** Flutter ScreenUtil
- **Animations:** Lottie

---

## 🔥 Technical Highlights

- **Atomic Firestore Transactions:** Uses `firestore.runTransaction` to simultaneously deduct stock and update customer history securely.
- **Offline Cache Fallback:** Traps network timeouts and degrades gracefully to `Shared Preferences` or Firebase cache, keeping the UI fully responsive.
- **Functional Error Handling:** The entire data pipeline leverages `dartz` to guarantee a predictable and crash-free error state management system.
- **Real-time Firestore Streams:** Live synchronization of inventory and data across the app.

---

## 👨‍💻 Author

Developed by **Eslam Emad**
