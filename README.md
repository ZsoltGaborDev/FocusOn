# FocusOn

A native iOS productivity app for turning a daily goal into manageable tasks and reviewing progress over time.

Built with Swift and UIKit, FocusOn combines local persistence with Core Data, scheduled reminders through UserNotifications, and progress charts powered by the third-party SwiftCharts library.

## Features

### Daily planning

- Define a goal for the day.
- Add and edit the tasks associated with that goal.
- Edit the daily goal.
- Mark tasks as completed or return them to an incomplete state.
- View a summary of completed and remaining tasks.
- Record goal completion when all tasks in a non-empty list are completed.

### History and progress

- Review recorded goals and completed tasks with their dates.
- View bar charts for completed tasks or achieved goals across the current day and the previous three days.
- Preserve daily records locally with Core Data.

### Reminders

- Schedule repeating local reminders with content based on the current task progress.
- Request notification permission through the native iOS authorization flow.

Notification delivery depends on user authorization and system settings.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Swift | Application logic |
| UIKit | Screens, table views, alerts, and user interactions |
| Storyboards and Auto Layout | Interface composition and layout |
| Core Data | Local storage of daily goals, tasks, and completion data |
| UserNotifications | Local reminder scheduling |
| SwiftCharts | Bar charts for historical progress |
| XCTest | Screen configuration and progress presentation tests |
| CocoaPods | Dependency management |

> SwiftCharts is a third-party library. It is not Apple's Swift Charts framework.

## Screens

- **Today:** create a daily goal, manage tasks, and track completion.
- **History:** review recorded goals and completed tasks.
- **Progress:** switch between task-completion and goal-achievement charts.

## Getting Started

### Requirements

- macOS with a compatible installation of Xcode.
- An iPhone or iOS Simulator running iOS 18.6 or later, matching the current app deployment target.
- CocoaPods to restore dependencies.

### Installation

1. Clone the repository and enter the directory containing the Podfile:

   ```bash
   git clone https://github.com/ZsoltGaborDev/FocusOn.git
   cd FocusOn/FocusON
   ```

2. Install the dependency versions recorded in `Podfile.lock`:

   ```bash
   pod install
   ```

3. Open the workspace:

   ```bash
   open FocusON.xcworkspace
   ```

4. Select the **FocusON** scheme and a compatible simulator or connected iPhone.
5. Configure your development team and bundle identifier when running on a physical device.
6. Build and run with **Command-R**.

Open the `.xcworkspace`, rather than the `.xcodeproj`, so Xcode includes the CocoaPods dependencies.

The app does not require an account or a backend service. Task and goal data are stored locally.

### Configuration note

The app target currently specifies iOS 18.6, while the Podfile still declares iOS 12.0. These settings have not yet been aligned. Updating the app deployment target alone does not establish compatibility of the complete project with a recent toolchain.

## Project Structure

```text
FocusON/
├── FocusON.xcodeproj/
├── FocusON.xcworkspace/
├── Podfile
├── Podfile.lock
├── FocusON/
│   ├── Components/       # Reusable task and history cells
│   ├── Model/            # Core Data model
│   ├── Resources/        # DataController and persistence operations
│   ├── Storyboard/       # Main application storyboard
│   ├── Utils/            # Notifications, colors, and view helpers
│   └── ViewControllers/  # Today, History, and Progress screens
└── FocusONTests/          # XCTest test suite
```

The current implementation uses UIKit view controllers and delegate-based communication. Persistence operations are grouped in `DataController`, and notification scheduling is handled by `Notifications`.

## Testing

The repository includes XCTest cases for:

- Screen titles and initial interface configuration.
- Table view delegates, data sources, and cell configuration.
- Progress summary text for different task-completion states.
- Progress screen controls.

To run the tests, open the workspace and select **Product > Test** (**Command-U**).

The presence of these tests does not imply comprehensive coverage. The test suite has not been executed as part of this documentation update, and compatibility with the current toolchain remains to be verified.

## Project Status

FocusOn is a personal learning and portfolio project originally developed in 2019. It demonstrates local data persistence, notification integration, and progress visualization in a UIKit application.

The source reflects an earlier stage of my iOS development experience. The recent deployment-target change is a maintenance step, not a complete modernization of the app.

### Known limitations and improvement opportunities

- Task deletion has a placeholder implementation and is not a completed feature.
- Reminder cancellation and completion-state behaviour need further review.
- The history screen's refresh behaviour and chart rendering lifecycle need improvement.
- The interface uses fixed sizing and requires further accessibility and layout testing.
- Force unwraps and forced casts should be reduced in favour of explicit error handling.
- Business logic should be separated further from view controllers to improve testability.
- Additional tests are needed for persistence, date boundaries, goal completion, and notification scheduling.

These are improvement opportunities, not features already implemented.

## Author

**Zsolt Gábor**

- [GitHub](https://github.com/ZsoltGaborDev)
- [LinkedIn](https://www.linkedin.com/in/zsolt-gabor/)

## Third-Party Dependencies

Progress charts use [SwiftCharts](https://github.com/i-schuetz/SwiftCharts), installed through CocoaPods. Refer to the dependency's license for its usage and redistribution terms.
