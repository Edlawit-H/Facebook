# Facebook Clone

A Flutter application that recreates the core features of Facebook, integrated with Firebase for back-end services.

## Features

- Splash Screen for app startup.
- Full Authentication:
  - Register with email and password.
  - Login with email and password.
  - Sign in using Google.
  - Success and error alerts for users.
- Automatic credential filling on the login screen after registration.
- Responsive Home Feed with posts.
- Route-based navigation between all screens.

## Tech Stack

- Frontend: Flutter (Dart)
- Backend: Firebase Authentication
- Design: Material 3

## Setup Instructions

### Prerequisites

- Flutter SDK installed.
- A Firebase project.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Edlawit-H/Facebook.git
   cd Facebook
   ```

2. Install packages:
   ```bash
   flutter pub get
   ```

3. Firebase Configuration:
   - Create a project in the Firebase Console.
   - Add your Android/Web app details.
   - Download the configuration files (google-services.json or firebase_options.dart).
   - Enable Email/Password and Google sign-in methods in the Firebase Authentication settings.

4. Run the project:
   ```bash
   flutter run
   ```

## Contributing

Feel free to submit pull requests or report issues to improve the project.

## License

This project is licensed under the MIT License.
