# Reclamation

A Flutter app for a fictional restaurant inspired by the Arknights game mode *Reclamation Algorithm: Tales Within the Sand*.

## Features

- **Menu management:** Add, edit and delete dishes. The database is populated with 26 dishes on first launch.
- **Plan builder:** Create a plan by selecting a date, setting a target cost and choosing dishes. The running total is displayed alongside the target. Dishes that would exceed the budget cannot be added.
- **Saved plans:** View saved plans sorted by date, search by date, and edit or delete existing plans.

The plans screen is the home screen. The menu can be opened using the icon in the top-right corner of the app bar.

## Requirements

- Flutter 3.50.1 (stable), which includes Dart 3.14.0. The project requires Dart `^3.14.0` as specified in `pubspec.yaml`.
- Android SDK and an Android emulator or physical device with USB debugging enabled.
- Android 7.0 (API 24) or later. This is the minimum SDK version configured for the project.
- Android is the only configured platform. The repository does not include `ios`, `web` or desktop platform folders.

Run the following command from the project directory to install the dependencies:

```bash
flutter pub get
```

The project uses `material_ui` 1.11.1, `sqflite` 2.4.6 and `path`. The `material_ui` package provides Flutter Material widgets, including `Scaffold`, `AppBar` and `TextField`, through its own import path.

## Running the App

### Android Studio

1. Install the Flutter plugin through Settings > Plugins. The Dart plugin is installed alongside it.
2. Open the project folder containing `pubspec.yaml`. If Android Studio cannot locate the Flutter SDK, set its location under Settings > Languages & Frameworks > Flutter.
3. Wait for the project to finish indexing and for dependencies to resolve. If prompted, run Tools > Flutter > Flutter Pub Get.
4. Start an emulator through Device Manager or connect an Android device with USB debugging enabled.
5. Select the device from the toolbar and make sure `main.dart` is selected as the run configuration.
6. Click the Run button or press `Shift+F10`.

The first build may take a few minutes while Gradle downloads the required dependencies.

Hot reload can be triggered using the lightning-bolt button or `Ctrl+\` to apply code changes without restarting the app.

### Command Line

Run the following commands from the project root. Make sure the Flutter SDK's `bin` directory is on your `PATH`.

```bash
flutter pub get
flutter devices
flutter run
```

`flutter devices` displays the connected emulators and devices. If multiple devices are available, specify the target using:

```bash
flutter run -d <device-id>
```

The `flutter run` command builds and installs the debug version of the app. While it is running, the following commands are available:

- `r` to hot reload.
- `R` to hot restart.
- `q` to stop the app.

## Project Structure

| Path | Description |
| --- | --- |
| `lib/main.dart` | Application entry point. Sets up the theme and opens `PlansScreen`. |
| `lib/theme.dart` | Colour palette and application-wide `ThemeData`. |
| `lib/dish.dart` | `Dish` and `OrderPlan` models, date formatting and cost formatting. |
| `lib/seed_data.dart` | Contains the 26 dishes inserted into the database on first launch. |
| `lib/db_helper.dart` | SQLite connection, database schema and queries. |
| `lib/plans_screen.dart` | Displays saved plans and handles date searches, editing and deletion. |
| `lib/new_plan_screen.dart` | Form for creating and editing plans, including budget validation. |
| `lib/menu_screen.dart` | Displays the menu and handles adding, editing and deleting dishes. |
| `lib/new_dish_screen.dart` | Dish form shared by the add and edit operations. |
| `assets/` | Application logo and dish icons. |

Screens access the database through `DbHelper.instance` rather than calling `sqflite` directly.

When a form successfully saves its data, it returns `true` through `Navigator.pop`, which causes the screen that opened the form to reload its data.

## Database

The app uses a local SQLite database named `reclamation.db`. It is created and populated with the initial dish data on first launch.

![Reclamation database schema](docs/schema_diagram.png)

## Additional Behaviour

- **Plan totals:** Saved plan totals are calculated using the current dish prices rather than storing a fixed total. Changing a dish's price can therefore cause an existing plan to exceed its original budget.
- **One plan per date:** Only one plan can be saved for each date. Attempting to create a second plan for an occupied date, or edit an existing plan to use one, displays an error message.
- **Dish icons:** The dish form does not support image selection. Newly created dishes use a default icon, while editing a dish preserves its existing icon.
- **Refreshing plans:** Returning from the menu screen reloads the saved plans. This ensures that changes to dish prices are reflected in the displayed plan totals.

## Credits

Dish names, descriptions and icons are sourced from the [Arknights Wiki](https://arknights.wiki.gg/) and are based on the provisions from *Tales Within the Sand*. These materials belong to their respective rights holders.

All dish prices were created for this assignment and are not taken from the game.
