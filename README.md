# Online Chat · Flutter Social UI

A Flutter learning project combining a social-feed interface with Firebase authentication examples. It demonstrates screen navigation, reusable feed layouts, and the first steps of Firebase integration.

## Current scope

- A main shell with **Home**, **Chat**, **Add Post**, **Users**, and **Settings** tabs.
- A sample feed with expandable text and social-action controls.
- Separate email/password sign-in and registration screens.
- Registration code that writes user data to a Firestore `users` collection.

The app currently starts at the main shell. The chat screen is a placeholder, and the add-post screen is a scaffold. This checkout does not implement a complete real-time messaging or publishing workflow.

## Stack

Flutter · Dart · Firebase Core · Firebase Authentication · Cloud Firestore · ReadMore.

The Dart constraint in [pubspec.yaml](pubspec.yaml) is `>=2.19.4 <3.0.0`. Use a compatible Flutter/Dart installation, or migrate the project before using Dart 3.

## Configure and run

1. Clone the project:

   ```bash
   git clone https://github.com/omarsaidkamel/online-chat.git
   cd online-chat
   flutter pub get
   ```

2. Create your own Firebase development project. Register the intended platform with its actual application identifier and install that project's platform configuration. The entry point calls `Firebase.initializeApp()`; it does not load a generated `firebase_options.dart`.
3. Enable Email/Password authentication and provision Firestore for development. Configure access rules appropriate to your own test data.
4. Select an emulator or connected device:

   ```bash
   flutter devices
   flutter run
   ```

Do not reuse an unrelated Firebase project or real user accounts for a demo.

## Explore the app

- Open **Home** to inspect the sample feed and expand its text.
- Switch between the bottom-navigation tabs.
- Open **Add Post** to see the current screen scaffold.
- For the authentication example, inspect [Login_Screen.dart](lib/Login_Screen.dart) and [Register_Screen.dart](lib/Register_Screen.dart); these are separate from the default landing flow.

## Code map

| Path | Purpose |
| --- | --- |
| `lib/main.dart` | Firebase initialization and application entry |
| `lib/Main_Screen.dart` | Main shell and tab navigation |
| `lib/Home_Screen.dart` | Sample feed |
| `lib/Login_Screen.dart` | Firebase sign-in example |
| `lib/Register_Screen.dart` | Account creation and Firestore write |
| `lib/Chat_Screen.dart` | Current chat placeholder |

## Development notes

Run `flutter analyze` after configuring a compatible SDK. No test suite or verified UI screenshots are checked in. Firebase service availability, rules, and device behavior have not been exercised during this documentation update.

