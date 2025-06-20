# Traveling Snails - MVVM Architecture Patterns

## Overview
This document outlines the established MVVM architecture patterns used throughout the Traveling Snails codebase to ensure consistency and maintainability.

## Core Principles

### 1. Root View + Content View Pattern
Based on the article "Massive views are the cause of most architectural problems in SwiftUI apps", we split views into two categories:

#### Root Views
- Serve as coordinators between UI and business logic layers
- Manage ViewModels and dependencies
- Handle navigation and external integration
- Minimal UI code - mainly coordination logic
- Examples: `TripDetailView`, `SettingsView`, `TripCalendarView`

#### Content Views  
- Focus solely on UI layout and rendering
- Receive simple data types (String, Int, URL, etc.)
- No direct model dependencies
- Highly reusable and testable
- Examples: `SettingsContentView`, `CalendarContentView`, `AddActivityFormContent`

### 2. ViewModel Patterns

#### Established Conventions:
```swift
@Observable
class SomeViewModel {
    // MARK: - Dependencies (injected)
    let dependency: SomeService
    private let modelContext: ModelContext
    
    // MARK: - State Properties
    var publicState: String = ""
    private var privateState: Bool = false
    
    // MARK: - Initialization
    init(dependency: SomeService, modelContext: ModelContext) {
        self.dependency = dependency
        self.modelContext = modelContext
    }
    
    // MARK: - Public Actions
    func performAction() {
        // Business logic here
    }
}
```

### 3. Global Settings Management Pattern

#### AppSettings with iCloud Sync Pattern
Used for app-wide configuration that needs persistence, global access, and iCloud synchronization:

```swift
@Observable
class AppSettings {
    static let shared = AppSettings()
    
    private let ubiquitousStore = NSUbiquitousKeyValueStore.default
    private let userDefaults = UserDefaults.standard
    
    // Public properties with automatic iCloud + UserDefaults persistence
    public var colorScheme: ColorSchemePreference {
        get {
            // Try iCloud first, fallback to UserDefaults, then system default
            if let cloudValue = ubiquitousStore.string(forKey: Keys.colorScheme),
               let preference = ColorSchemePreference(rawValue: cloudValue) {
                return preference
            }
            if let localValue = userDefaults.string(forKey: Keys.colorScheme),
               let preference = ColorSchemePreference(rawValue: localValue) {
                return preference
            }
            return .system
        }
        set {
            // Write to both stores simultaneously for reliability
            ubiquitousStore.set(newValue.rawValue, forKey: Keys.colorScheme)
            userDefaults.set(newValue.rawValue, forKey: Keys.colorScheme)
            ubiquitousStore.synchronize()
        }
    }
    
    // Private init ensures singleton usage
    private init() {
        setupNotificationHandling()
    }
    
    private func setupNotificationHandling() {
        // Handle iCloud changes from other devices
        NotificationCenter.default.addObserver(
            forName: NSUbiquitousKeyValueStore.didChangeExternallyNotification,
            object: ubiquitousStore,
            queue: .main
        ) { [weak self] notification in
            self?.handleiCloudChange(notification)
        }
    }
}
```

#### Why NSUbiquitousKeyValueStore for User Settings

**✅ CORRECT Pattern (Current Implementation):**
- **NSUbiquitousKeyValueStore**: Purpose-built for user preferences that sync across devices
- **UserDefaults fallback**: Provides reliability when iCloud is unavailable
- **Automatic notifications**: Built-in change notifications when other devices update settings
- **Apple-recommended**: Official Apple solution for syncing user preferences

**❌ WRONG Pattern (Previous Implementation):**
- **SwiftData for user preferences**: Overkill for simple key-value settings
- **Fatal crashes**: SwiftData model lifecycle issues with singleton settings access
- **Complexity**: Relationship management unnecessary for simple preferences

#### SettingsViewModel Integration
ViewModels expose settings through computed properties:

```swift
@Observable @MainActor
class SettingsViewModel {
    private let appSettings = AppSettings.shared
    
    // Expose settings as computed properties for UI binding
    var colorScheme: ColorSchemePreference {
        get { appSettings.colorScheme }
        set { appSettings.colorScheme = newValue }
    }
}
```

#### Global Application in ContentView
Settings are applied at the root level for app-wide effect:

```swift
struct ContentView: View {
    @State private var appSettings = AppSettings.shared
    
    var body: some View {
        mainContent
            .preferredColorScheme(appSettings.colorScheme.colorScheme)
    }
}
```

#### Current ViewModels:
- **ActivityFormViewModel**: Form state management and validation
- **CalendarViewModel**: Calendar state and coordination
- **SettingsViewModel**: Settings operations and state

### 3. Service Layer Patterns

#### Service Responsibilities:
- Pure business logic operations
- Data transformation and validation
- External API interactions
- Stateless operations when possible

#### Examples:
- **ActivityTemplateProvider**: Template creation logic
- **ActivitySaveService**: Persistence operations
- **CalendarDateProvider**: Date calculations
- **DataManagementService**: Import/export operations

### 4. Dependency Injection

#### ViewModels receive dependencies through initializers:
```swift
// Good: Dependencies injected
init(trip: Trip, modelContext: ModelContext, service: SomeService) {
    self.trip = trip
    self.modelContext = modelContext
    self.service = service
}

// Avoid: Direct environment access in ViewModels
@Environment(\.modelContext) private var modelContext // ❌ Don't do this in ViewModels
```

#### Root Views handle environment dependencies:
```swift
struct SomeRootView: View {
    @Environment(\.modelContext) private var modelContext
    @State private var viewModel: SomeViewModel?
    
    var body: some View {
        if let viewModel = viewModel {
            SomeContentView(viewModel: viewModel)
        } else {
            ProgressView("Loading...")
                .onAppear {
                    viewModel = SomeViewModel(modelContext: modelContext)
                }
        }
    }
}
```

### 5. Testing Patterns

#### TDD Approach:
1. **Red**: Write failing tests expecting new architecture
2. **Green**: Implement minimum code to make tests pass
3. **Refactor**: Clean up while keeping tests green

#### Test Structure:
```swift
@Suite("Component Tests")
struct ComponentTests {
    @Suite("Business Logic")
    struct BusinessLogicTests {
        @Test("specific behavior")
        func testSpecificBehavior() {
            // Test business logic in isolation
        }
    }
    
    @Suite("UI Behavior") 
    struct UIBehaviorTests {
        @Test("ui interaction")
        func testUIInteraction() {
            // Test UI behavior with mock dependencies
        }
    }
}
```

## Platform-Specific Navigation Architecture

### Adaptive Navigation Pattern

The app implements platform-specific navigation to provide optimal user experience:

#### iPhone Navigation
```swift
// Native TabView for bottom tab bar
TabView(selection: $selectedTab) {
    tripsTab.tabItem { Label("Trips", systemImage: "airplane") }.tag(0)
    organizationsTab.tabItem { Label("Organizations", systemImage: "building.2") }.tag(1)
    settingsTab.tabItem { Label("Settings", systemImage: "gear") }.tag(2)
}
```

#### iPad Navigation  
```swift
// Custom bottom tab bar to avoid navigation title overlap
VStack(spacing: 0) {
    // Content area with switch statement for selected tab
    switch selectedTab {
    case 0: tripsTab
    case 1: organizationsTab  
    case 2: settingsTab
    default: tripsTab
    }
    
    // Custom bottom tab bar with material background
    HStack(spacing: 0) {
        iPadTabButton(title: "Trips", icon: "airplane", isSelected: selectedTab == 0)
        iPadTabButton(title: "Organizations", icon: "building.2", isSelected: selectedTab == 1) 
        iPadTabButton(title: "Settings", icon: "gear", isSelected: selectedTab == 2)
    }
    .frame(height: 60)
    .background(.regularMaterial)
}
```

### Benefits of Adaptive Navigation:
- **iPhone**: Native TabView provides system-standard bottom tabs
- **iPad**: Custom implementation avoids navigation title overlap issues
- **Consistent UX**: Both platforms feel native while maintaining feature parity
- **Maintainable**: Shared content views with platform-specific navigation containers

## File Organization

### Current Structure:
```
Views/
├── Calendar/           # Calendar-specific views
├── FileAttachments/    # File attachment views
├── HelperViews/        # Reusable UI components
├── Organizations/      # Organization views
├── Settings/           # Settings views including DatabaseCleanupView
├── Trips/              # Trip views
├── Unified/            # Generic/unified views
└── UnifiedTripActivities/ # Trip activity views

ViewModels/             # Business logic and state management
├── SettingsViewModel.swift  # Enhanced with database cleanup functionality
├── CalendarViewModel.swift
└── SettingsViewModel.swift

Helpers/                # Utility functions
Managers/               # Service layer classes
Models/                 # Data models and extensions
```

### Target Structure (Post-Refactoring):
```
Views/
├── Root/               # Root views (MVVM coordinators)
├── Content/            # Content views (UI only)
└── Components/         # Reusable UI components

ViewModels/             # Business logic and state management
Services/               # Pure business logic services
Helpers/                # Utility functions
Models/                 # Data models and extensions
```

## Code Quality Standards

### ✅ Good Patterns:
- ViewModels under 200 lines
- Content views under 100 lines
- Clear separation of concerns
- Dependency injection
- Comprehensive test coverage

### ❌ Anti-Patterns:
- Views over 200 lines (massive views)
- Business logic in view `body` 
- Direct model access in content views
- Environment dependencies in ViewModels
- Untestable code

## Next Steps

1. **UnifiedNavigationView Refactoring**: Split 492-line view into proper MVVM
2. **Directory Restructure**: Organize files by responsibility
3. **File Renaming**: Clear naming conventions (Root/Content suffixes)
4. **Service Extraction**: Move remaining business logic to services

This architecture ensures scalable, maintainable, and testable SwiftUI applications following established best practices.