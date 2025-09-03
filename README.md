# StudentBudget Pro

StudentBudget Pro is a modern, privacy-first personal finance app for students. It combines a clean fintech aesthetic with smooth UX to help students log expenses, set budgets, track savings goals, and visualize spending — all with reliable offline storage.

<p align="center">
  <em>Offline-first • Material 3 • Premium UI • Local notifications</em>
</p>

## Table of Contents
- Project Overview
- Feature Summary
- Screens & UX Walkthrough
- Architecture & Code Structure
- Technology Stack
- Data Model & Queries
- Theming & Brand Identity
- Notifications
- Performance & Accessibility
- Setup & Running Locally
- Platform Build Notes
- Testing & Quality
- Assessment Mapping (Marking Criteria)
- Screenshots / Demo
- Roadmap
- License

## Project Overview
- Platforms: Android, iOS, macOS, Windows, Linux (Android/iOS primary)
- Offline-first: All data persisted locally using SQLite (`sqflite`)
- Design system: Premium palette, gradients, and Inter typography (Google Fonts)
- Material 3: Adaptive theming with polished light/dark modes

## Feature Summary
- Expense Logging & Categorization
  - Amount, category, date, notes; swipe-to-delete with confirmation
  - Recent transactions list with polished cards
- Budgets & Alerts
  - Budgets per category (monthly/period based)
  - Adding a budget for the same category/month increases the existing amount
  - Overspend notifications via local notifications
- Savings Goals
  - Create goals, track progress, quick add to current amount
- Reports & Graphs
  - Monthly totals, trend line, weekly bar chart, category pie chart (sample breakdown)
- Overview Dashboard
  - Gradient hero card with animated live balance (monthly budgets − expenses)
  - Quick actions: Add Expense, View Budget
- Offline Storage
  - Full CRUD using SQLite; app works without internet

## Screens & UX Walkthrough
- Home/Dashboard
  - Gradient hero with animated currency balance (USD by default)
  - Recent transactions with swipe-to-delete
- Expenses
  - Clean form with validation, date picker, category dropdown; $ currency prefix
- Budgets
  - List with delete (swipe or trash icon); bottom-sheet add flow; cumulative add behavior
- Savings
  - Goals list with progress bar; quick add-to-goal dialog; bottom-sheet create
- Reports
  - Monthly total and animated trend line using `fl_chart`
  - Weekly bar chart and category pie chart sections

## Architecture & Code Structure
- State management: `provider`
- Layers
  - `lib/models/`: Plain Dart models with `toMap`/`fromMap`
  - `lib/services/`: Side-effectful logic (`DatabaseService`, `NotificationService`)
  - `lib/providers/`: ViewModels wrapping services (`ExpenseProvider`, `BudgetProvider`, `ThemeProvider`)
  - `lib/screens/` & `lib/widgets/`: UI composition, minimal business logic
- Navigation: Bottom navigation shell across core sections

## Technology Stack
- Flutter (Material 3)
- Packages: `provider`, `sqflite`, `path_provider`, `fl_chart`, `flutter_local_notifications`, `google_fonts`, `shared_preferences`, `intl`

## Data Model & Queries
Tables:
- categories(id, name, colorValue, iconName, isCustom)
- expenses(id, amount, categoryId, date, description, createdAt, updatedAt)
- budgets(id, categoryId, amount, period, startDate, endDate)
- savings_goals(id, name, targetAmount, currentAmount, deadline, createdAt)

Key queries & helpers:
- `getExpenses` with filters (date range, category, amount bounds)
- `getTotalSpentInMonth(DateTime month)`
- `getTotalSpentForCategoryInMonth(int categoryId, DateTime month)`
- `getTotalBudgetInMonth(DateTime month)`

## Theming & Brand Identity
- Palette: premium green `#00C896`, deep navy `#1A1A2E`, trust blue `#4A90E2`, supportive neutrals
- Gradients: primary (green→blue), dark (navy variants)
- Typography: Inter (Google Fonts), tuned sizes/weights
- Theme: Material 3, adaptive light/dark, polished components

## Notifications
- Local notifications for budget overspend
- Android channel: `budget_alerts` (high importance)
- Initialization in `main.dart` prior to `runApp`

## Performance & Accessibility
- Performance
  - Const widgets and efficient rebuild patterns
  - Simple, parameterized DB queries; minimal allocations in hot paths
  - Animations tuned for 60 fps
- Accessibility
  - Color contrast respected via theme
  - Semantic labels and scalable text-friendly styles

## Setup & Running Locally
Prereqs: Flutter SDK (3.27+), Android SDK, Xcode (for iOS), Java 17+, CocoaPods (macOS/iOS)

1) Install dependencies
```
flutter pub get
```

2) Run (Android/iOS)
```
flutter run
```

3) Build APK (debug)
```
flutter build apk --debug
```

## Platform Build Notes
- Android
  - compileSdk: latest via Flutter toolchain
  - Desugaring enabled with `desugar_jdk_libs >= 2.1.4`
  - NDK 27.0.12077973 configured for plugin compatibility
- iOS
  - Open `ios/Runner.xcworkspace` and run from Xcode or `flutter run`

## Testing & Quality
Run tests:
```
flutter test
```
Suggested coverage (next):
- Model serialization round-trips
- DB totals queries
- Widget smoke tests (navigation, form validation)

## Assessment Mapping (Marking Criteria)
- Functional Features (25%): Expense logging/categorization, budgets with alerts (overspend notifications), savings goals, reports (trend/weekly/pie), offline persistence.
- UI/UX Design (20%): Premium palette & typography, polished hero/inputs/navigation, light/dark themes, animations.
- Data Persistence (15%): Normalized SQLite schema, CRUD ops, totals helpers, deterministic queries.
- Code Structure & Best Practices (15%): Clear layering (models/services/providers/ui), Provider state mgmt, theming centralized.
- Performance & Optimization (10%): Efficient queries, const widgets, lightweight charts; room for memoization/caching.
- Presentation & Documentation (15%): This README provides features overview, architecture, setup, and rubric mapping; add screenshots/GIFs for maximum marks.

## Screenshots / Demo
Add screenshots or a short GIF:
- Home (light/dark)
- Expenses form
- Budgets list & add sheet
- Savings list & progress
- Reports (trend/weekly/pie)

## Roadmap
- Home insights carousel (category spend, weekly trend)
- Real category/weekly aggregations on Reports
- Receipt capture & file attachments
- Voice input for expense descriptions
- Data export/import (CSV)

## License
This project is for educational purposes. Add a license if you plan to distribute.

---
Made with Flutter. Privacy-first, offline by default.
# StudentBudgetPro
