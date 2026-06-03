# Jakarta Landmark Guide

A Flutter application designed to guide users through the iconic landmarks of Jakarta, Indonesia. This app provides detailed information about various landmarks, including historical context, cultural significance, and comprehensive transportation access options to help you navigate the city efficiently.

## Features

- **Explore Landmarks**: Discover key landmarks across Jakarta such as Monas, Kota Tua, TMII, and more.
- **Detailed Information**: View comprehensive details including descriptions, ticket prices (if any), and accessibility options.
- **Transportation Access**: Get structured transportation routes (TransJakarta, MRT, KRL Commuterline, LRT) tailored for each landmark, including nearby stops and fare estimates.
- **Quick Categories**: Filter landmarks based on categories like Historic, Cultural, Nature, Sports, etc.
- **Offline Assets**: Includes high-quality local assets and icons for different transportation modes.

## Tech Stack

- **Frontend**: Flutter (Dart)
  - `http` for API communication
  - `google_fonts` for typography
  - `lucide_icons` and `cupertino_icons` for iconography
  - `flutter_svg` for scalable vector graphics
- **Backend**: PHP
- **Database**: MySQL (Relational database structure for landmarks and transportation routes)

## Project Structure

- `lib/` - Contains the Flutter frontend code.
  - `screens/` - UI screens like `explore_screen.dart` and `about_landmark_screen.dart`.
- `backend/` - Contains the PHP backend scripts and SQL database setup.
  - `database_setup.sql` - Script to initialize the MySQL database schema and populate it with initial landmark and transport data.
  - `get_landmarks.php` - API endpoint to retrieve landmark data.
- `assets/` - Contains local images and icons.

## Setup Instructions

### Prerequisites

- Flutter SDK (^3.11.5)
- A local web server with PHP and MySQL (e.g., XAMPP, MAMP, or Docker)

### Backend Setup

1. Start your MySQL server.
2. Create a new database or use the provided script to set it up automatically:
   Run the `backend/database_setup.sql` script in your MySQL environment. This will create the `landmark_transport_db` database, the `landmarks` and `transportation_access` tables, and populate them with sample data.
3. Configure your PHP scripts (like `db_connect.php`) with your local MySQL credentials.
4. Host the `backend/` folder on your local web server so the Flutter app can access the API endpoints.

### Frontend Setup

1. Clone the repository and navigate to the project directory:
   ```bash
   cd jktlandmark
   ```
2. Install dependencies:
   ```bash
   flutter pub get
   ```
3. Update the API base URL in your Flutter code to point to your local PHP server (e.g., `http://10.0.2.2/jktlandmark/backend/` for Android emulator).
4. Run the app:
   ```bash
   flutter run
   ```

## Development and Debugging

This project is configured to support dual-platform debugging (Windows and Android). Use the appropriate launch configurations in your IDE (like VS Code `launch.json`) to run on multiple devices simultaneously.

## License

This project is not configured for publishing to pub.dev (`publish_to: 'none'`).
