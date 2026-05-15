🌿 ArogyaSahaya (आरोग्यसहाय)
ArogyaSahaya is a modern, offline-first Android application designed to be a comprehensive digital health companion. It focuses on empowering users to manage their health records, track vitals, and stay connected with local health services (like ASHA workers) even without a constant internet connection.

🚀 Key Features
Offline-First Architecture: All medical data is stored locally using Room DB, ensuring privacy and accessibility in remote areas.
Secure Authentication: Supports both Email/Password and Mobile Number login/registration.
Comprehensive Health Profile: Onboarding process to capture chronic conditions, blood group, and emergency contacts.
Medicine Reminders: Automated notifications to ensure you never miss a dose.
ASHA Connect: View upcoming health camps and schedule visits from ASHA (Accredited Social Health Activist) workers.
Emergency SOS: One-tap SOS feature to alert emergency contacts via SMS and Phone Call.
Multilingual Support: Available in English, Hindi (हिंदी), and Kannada (ಕನ್ನಡ).
Health Analytics: Visual representation of health trends using MPAndroidChart.
Modern UI: Clean, accessible design with full support for Dark Mode.
🛠 Tech Stack
Language: Kotlin
Architecture: MVVM (Model-View-ViewModel) with Clean Architecture principles.
DI: Hilt for dependency injection.
Database: Room for local persistence.
UI Framework: Material Design 3, ViewBinding, and Navigation Component.
Async/Background: Coroutines, Flow, and WorkManager.
Graphics: MPAndroidChart for health data visualization.
📦 Getting Started
Prerequisites
Android Studio Hedgehog (2023.1.1) or higher.
JDK 17.
Android Device/Emulator with API 24 (Nougat) or higher.
Installation
Clone the repository:
git clone https://github.com/yourusername/ArogyaSahaya.git
Open the project in Android Studio.
Wait for Gradle sync to complete.
Run the app on your device/emulator.
📱 Permissions
The app requires the following permissions to provide full functionality:

POST_NOTIFICATIONS: For medicine and health camp reminders.
SEND_SMS & CALL_PHONE: For emergency SOS triggers.
SCHEDULE_EXACT_ALARM: For precise timing of medication alerts.
RECEIVE_BOOT_COMPLETED: To reschedule reminders after a device restart.
📂 Project Structure
com.arogyasahaya
├── data
│   ├── dao         # Room Data Access Objects
│   ├── database    # Room Database Configuration
│   ├── entity      # Database Models
│   └── repository  # Data Source Management
├── di              # Hilt Modules
├── notifications   # AlarmReceivers & Workers
├── ui              # Activities & Fragments (grouped by feature)
│   ├── auth        # Login & Registration
│   ├── home        # Dashboard
│   ├── asha        # Health Camp logic
│   └── onboarding  # User Profile setup
└── viewmodel       # Feature ViewModels
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🙏 Acknowledgements
Special thanks to the Android Developer community for the excellent libraries and documentation.
Inspired by the dedication of ASHA workers in rural healthcare.
