# Components
The tree below describes the layout arrangement of the components.
```
App
├── Home
|   ├── Project
|   |   ├── ProjectTestResult
|   |   └── Sequence
|   |       ├── BrowserTestResult
|   |       |   └── ActionTestResult
|   |       |       └── LocatorTestResult
|   |       ├── Action
|   |       └── SequenceTestResult
|   └── Statusbar
├── ReRecord
|   ├── BrowserWindow
|   └── Statusbar
├── Record
|   ├── BrowserWindow
|   └── Statusbar
└── Settings
    ├── GeneralSettings
    ├── WebdriverSettings
    └── Statusbar
```

## App
Root of the application. Manages different pages via the angular router.

## BrowserWindow
Component with simple web browser functions. Records all actions independent from an HTML element. Communicates with the \<webview\> directive.

## Home
Contains all components to review data of the current project, its recorded sequences and its test results.

## Project
Provides functions to create a new sequence. Has links to all recorded sequences of the project.

## Statusbar
Displays the current application status and metadata.

# Directives
```
App
└── WebviewDirective
```

## WebviewDirective
Displays web content and has record capabilities.