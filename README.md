# ChatterFlow Android

<div align="center">

<img src="https://img.shields.io/badge/Kotlin-Android-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin Android" />
<img src="https://img.shields.io/badge/Architecture-MVVM%20%2B%20Clean%20Architecture-02569B?style=for-the-badge" alt="Architecture" />
<img src="https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
<img src="https://img.shields.io/badge/DI-Hilt-2E7D32?style=for-the-badge" alt="Hilt DI" />
<img src="https://img.shields.io/badge/UI-Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white" alt="Material 3" />

<br />

**A real-time one-to-one Android messaging application engineered with Kotlin, Clean Architecture, MVVM, Hilt, Coroutines, StateFlow, and Firebase.**

<br />

<a href="https://drive.google.com/file/d/1ik90zePMXKlf1uyM5PjgALP7ASfoOx0K/view?usp=drivesdk">
  <img src="https://img.shields.io/badge/Download%20Latest-APK-4F7CAC?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" />
</a>

</div>

---

## Overview

**ChatterFlow** is a full-featured, real-time one-to-one chat application for Android built with **Kotlin** and **Firebase**. Designed with scalability, clean separation of concerns, and responsive state management in mind, it covers the complete lifecycle of a modern messaging app—from secure user authentication and re-authentication to live message delivery states, typing indicators, unread counters, profile editing, and bilingual theming.

---

## Download

Try the latest stable build directly on your Android device:

- **Android APK:** [Download ChatterFlow APK (Google Drive)](https://drive.google.com/file/d/1ik90zePMXKlf1uyM5PjgALP7ASfoOx0K/view?usp=drivesdk)

---

## Screenshots

| Authentication | |
| :---: | :---: |
| <img src="screenshots/01_login.png" width="170" alt="Login Screen" /><br /><sub>Login Screen</sub> | <img src="screenshots/02_register.png" width="170" alt="Register Screen" /><br /><sub>Register Screen</sub> |

| Users & Real-Time Chat | |
| :---: | :---: |
| <img src="screenshots/03_users.png" width="170" alt="Users Screen" /><br /><sub>Users Directory</sub> | <img src="screenshots/04_chat.png" width="170" alt="Chat Screen" /><br /><sub>Real-Time Chat</sub> |

| Account & Settings | Message Actions |
| :---: | :---: |
| <img src="screenshots/05_account.png" width="170" alt="Account Screen" /><br /><sub>Account Profile</sub> | <img src="screenshots/07_message.png" width="170" alt="Message Actions" /><br /><sub>Message Actions</sub> |

| Application Settings | |
| :---: | :---: |
| <img src="screenshots/06_settings.png" width="170" alt="Settings Screen" /><br /><sub>Settings (Language & Theme)</sub> | |

---

## Key Features

### Authentication & Security
- User registration and login powered by **Firebase Authentication**.
- Persistent session management and secure logout.
- Mandatory user **re-authentication** flow prior to sensitive password updates.
- Structured authentication error mapping with clear user feedback.

### User Discovery & Chat Management
- Browse all registered users and search dynamically.
- Initiate instant one-to-one conversations using **deterministic chat IDs** for user pairs to prevent duplicate chat threads.
- Real-time chat list displaying the latest message preview and **unread message counters**.

### Real-Time Messaging Experience
- Instant bidirectional message sending and receiving via **Cloud Firestore** snapshot listeners.
- Accurate message timestamps and automatic chronological **date separators**.
- Full message control via long-press contextual actions: **Edit**, **Delete**, and **Copy**.
- Real-time message delivery lifecycle tracking (**Sent**, **Delivered**, and **Seen**).
- Live **typing indicators** synchronized per conversation.

### Account & Profile Management
- View active user profile metadata.
- Edit display name and personal bio in real time.
- Update account password securely.

### Localization & Theming
- Full **Arabic** and **English** language support (including RTL/LTR layout adaptation).
- **Light Mode**, **Dark Mode**, and **System Default** theme switching built on **Material 3**.

---

## Architecture & Engineering Design

**ChatterFlow** is structured around **MVVM** and **Clean Architecture** principles to decouple presentation logic from business rules and Firebase data sources:

- **Presentation Layer:** Activities, Fragments, `RecyclerView` adapters, `ViewBinding`, and `ViewModel` classes exposing immutable UI state via `StateFlow`.
- **Domain / Use Case Layer:** Encapsulated business operations (`Use Cases`) orchestrating authentication, chat initialization, messaging actions, and profile updates.
- **Data Layer:** Repositories abstracting **Firebase Authentication** and **Cloud Firestore** operations, paired with dedicated **Mappers** to transform Firestore documents/DTOs into clean domain models.
- **Asynchronous Execution:** Powered by **Kotlin Coroutines** and reactive streams for non-blocking I/O and real-time UI updates.
- **Error Handling:** Centralized mapping of Firebase and network exceptions into domain/UI-friendly error types so data-layer exceptions never leak into the UI.

---

## Project Structure

The codebase is modularized into feature-driven and shared architectural packages:

```text
com.example.chatapp/
│
├── a_application/        # Application class & Dependency Injection setup
├── a_authentication/     # Login, registration, session & re-authentication flows
├── b_user_list/          # Registered users directory & search
├── c_listChatUser/       # Active conversations list, last message & unread counts
├── d_chat_Document/      # Chat room metadata, deterministic IDs & typing status
├── e_messageChatId/      # Real-time messages, delivery states & message actions
├── mapper/               # Data-to-domain and domain-to-data mappers
├── utils/                # Shared helpers, error mappers, extensions & constants
└── MainActivity.kt       # Single-activity navigation host & theme/locale management
```

---

## Firebase Integration

| Service | Responsibilities in ChatterFlow |
| :--- | :--- |
| **Firebase Authentication** | User sign-up, sign-in, session persistence, credential re-authentication, and password updates. |
| **Cloud Firestore** | Real-time synchronization of user profiles, chat documents, message streams, delivery/read receipts (`Sent` / `Delivered` / `Seen`), typing status, last message previews, and unread counters via snapshot listeners. |

---

## Tech Stack

| Category | Technologies & Libraries |
| :--- | :--- |
| **Language & Platform** | Kotlin, Android SDK |
| **Architecture** | MVVM, Clean Architecture (Use Cases, Repositories, Mappers) |
| **Dependency Injection** | Hilt |
| **Asynchronous & State** | Kotlin Coroutines, `StateFlow` |
| **Backend & Cloud** | Firebase Authentication, Cloud Firestore |
| **UI & Navigation** | XML Layouts, Material 3, ViewBinding, Navigation Component |

---

## Getting Started

### Prerequisites
- **Android Studio** (latest stable version recommended)
- **Android SDK** & **Kotlin**
- A configured **Firebase Project**

### Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/ahmedaldhmshidev-art/ChatterFlow-Android.git](https://github.com/ahmedaldhmshidev-art/ChatterFlow-Android.git)
   ```
2. **Open in Android Studio** and allow Gradle to sync dependencies.
3. **Connect Firebase:**
   - Create or select a project in the [Firebase Console](https://console.firebase.google.com/).
   - Register the Android app with package name `com.example.chatapp`.
   - Download `google-services.json` and place it inside the `app/` directory.
   - Enable **Email/Password** sign-in under **Firebase Authentication**.
   - Create a **Cloud Firestore** database and configure your security rules.
4. **Build and Run** the project on an Android device or emulator.

---

## Project Status

**Completed & Stable** — Represents the current stable release of ChatterFlow, featuring end-to-end authentication, real-time messaging, message receipts, typing indicators, profile management, and multi-language/theme customization.

---

## Author

**Ahmed Ali Aldhmshi**  
GitHub: [@ahmedaldhmshidev-art](https://github.com/ahmedaldhmshidev-art)
