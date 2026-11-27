# HealSphere 🩺

A healthcare mobile app built with **Flutter** and **Firebase** as my final-year project. Patients can find doctors and book appointments, order medicines, book lab tests and get health guidance, while admins manage everything from a dashboard.

## ✨ Features

**For patients**
- 🔐 Sign up / log in with Firebase Authentication
- 👩‍⚕️ Find doctors, view profiles, book appointments and see appointment history
- 💊 Browse medicines, view details and place orders
- 🧪 Browse and book lab tests
- 🤖 AI health chatbot (OpenAI API, with offline fallback answers)
- 🚨 Emergency contacts page
- ⏰ Medication reminders
- 📏 BMI calculator, daily health tips and health news

**For admins**
- Admin dashboard to manage users, doctors, pharmacy stock, lab tests and orders

## 🛠️ Tech stack

- **Flutter** (Dart 3.8)
- **Firebase:** Authentication, Cloud Firestore, Cloud Messaging, Analytics
- **OpenAI API** for the chatbot

## 📂 Project structure

```
lib/
├── admin_dashboard/   # Admin screens (users, doctors, pharmacy, lab tests, orders)
├── buy_medicine/      # Medicine list, details, ordering
├── chatbot/           # Chatbot UI + API service
├── cloud_firestore/   # Firestore service layer
├── extra_pages/       # BMI, reminders, tips, news, emergency, appointments
├── find_doctor/       # Doctor list, details, booking, history
├── lab_test_folder/   # Lab test list and details
├── screens/           # Main dashboard
└── main.dart
```

## 🚀 Getting started

```bash
git clone https://github.com/duaabrar/My_FinalYear_project.git
cd My_FinalYear_project
flutter pub get
flutter run
```

**Firebase:** create a Firebase project and add your own `android/app/google-services.json` (and `GoogleService-Info.plist` for iOS).

**Chatbot:** put your OpenAI API key in `lib/chatbot/chat_service.dart` (`apiKey`). Never commit a real key.
