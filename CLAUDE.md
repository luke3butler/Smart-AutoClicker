# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Klick'r (formerly Smart AutoClicker) is an Android auto-clicker application with unique image detection capabilities using OpenCV. It combines simple auto-clicking functionality with sophisticated computer vision-based automation.

## Build System & Commands

### Requirements
- JDK 21 (Zulu distribution recommended)
- Android NDK (latest version available on the runner)
- CMake 3.22.1 (for native C++ compilation)

### Build Flavors & Variants
The project has two flavors: `fDroid` and `playStore`, each with `debug` and `release` build types.

### Common Commands

**Run all unit tests:**
```bash
./gradlew testFDroidDebugUnitTest
```

**Run tests for a specific module:**
```bash
./gradlew :core:smart:processing:testFDroidDebugUnitTest
```

**Build debug APK:**
```bash
./gradlew assembleFDroidDebug
```

**Build release APK and bundle:**
```bash
./gradlew assembleFDroidRelease bundleFDroidRelease
```

**Clean build:**
```bash
./gradlew clean
```

**Check for lint issues:**
```bash
./gradlew lintFDroidDebug
```

## Module Architecture

The project follows Clean Architecture principles with clear separation between layers. It uses a multi-module Gradle setup:

### Core Modules

**core/common/***
- Common utilities shared across the application
- `actions`: Action execution framework
- `android`: Android-specific utilities
- `base`: Base classes and extensions
- `bitmaps`: Bitmap handling and caching
- `display`: Screen capture and display recording (MediaProjection API)
- `overlays`: Overlay UI management (WindowManager-based)
- `permissions`: Runtime permission handling
- `quality`: Build quality tools and configuration
- `settings`: Shared settings management
- `ui`: Common UI components

**core/dumb/**
- Simple auto-clicker functionality without image detection
- Regular mode for straightforward repetitive tasks

**core/smart/***
- Smart auto-clicking with image detection capabilities
- `database`: Room database for scenario persistence
- `detection`: Native C++ image detection with OpenCV (see Native Code section)
- `domain`: Domain models (Scenarios, Events, Conditions, Actions)
- `processing`: Event processing, condition verification, and action execution

### Feature Modules

Each feature is isolated in its own module:
- `backup`: Scenario backup/restore functionality
- `dumb-config`: Configuration UI for regular mode
- `notifications`: Notification management
- `quick-settings-tile`: Quick Settings tile integration
- `revenue`: Monetization (PlayStore flavor only)
- `review`: App review prompts
- `smart-config`: Configuration UI for smart scenarios
- `smart-debugging`: Debugging tools for image detection
- `tutorial`: Interactive tutorials

### Main Application Module

**smartautoclicker/**
- Main application entry point
- Activity hosting and navigation
- Application-level dependency injection setup

## Native Code Compilation (OpenCV Detection)

### Location
Native C++ code is in `core/smart/detection/src/main/cpp/`

### Structure
- `detector/detector.cpp`: Main JNI bridge and detection orchestration
- `detector/matching/template_matcher.cpp`: OpenCV template matching implementation
- `detector/images/screen_image.cpp`: Screen bitmap processing
- `detector/images/condition_image.cpp`: Condition bitmap processing

### Build Process
The detection module automatically downloads and compiles OpenCV from source:
- OpenCV version is defined in `libs.versions.toml`
- Only `core` and `imgproc` modules are built (`-DBUILD_LIST=core,imgproc`)
- Source is downloaded to `core/smart/detection/src/release/opencv`
- CMake configuration is in `core/smart/detection/src/CMakeLists.txt`

### Key OpenCV Settings
- Template matching algorithm: `TM_CCOEFF_NORMED` (Normalized Cross-Correlation)
- Two-stage validation: coefficient threshold + color similarity
- JNI library name: `smartautoclicker`

### Native Development
To work on native code:
1. Ensure Android NDK environment variables are set (`ANDROID_NDK`, `ANDROID_NDK_HOME`, `ANDROID_NDK_ROOT`)
2. Build the detection module: `./gradlew :core:smart:detection:assembleFDroidRelease`
3. Native library will be compiled and packaged into the module

## Key Architectural Patterns

### Image Detection Flow
```
DisplayRecorder (MediaProjection) → DetectorEngine → ScenarioProcessor
    → ConditionsVerifier → ImageDetector → NativeDetector (JNI)
    → C++ Detector → TemplateMatcher (OpenCV)
```

**Key Files:**
- `core/smart/processing/data/DetectorEngine.kt`: Orchestrates screen recording and detection lifecycle
- `core/smart/processing/data/processor/ScenarioProcessor.kt`: Processes frames and executes actions
- `core/smart/processing/data/processor/ConditionsVerifier.kt`: Verifies image and trigger conditions
- `core/smart/detection/src/main/java/.../NativeDetector.kt`: JNI wrapper
- `core/smart/detection/src/main/cpp/detector/matching/template_matcher.cpp`: Core matching logic

### Dependency Injection
- Uses Hilt for dependency injection throughout the app
- Module-level Hilt components defined in each feature
- Application component in main `smartautoclicker` module

### Database
- Room database for scenario persistence (`core/smart/database`)
- Migration tests ensure database schema changes don't break existing data
- See `core/smart/database/src/test/java/.../migrations/` for migration patterns

### Overlay Management
- Custom overlay system using WindowManager API (`core/common/overlays`)
- Lifecycle-aware overlay management with `OverlayManager`
- Supports both fullscreen and menu overlays

## Build Logic Conventions

Custom Gradle convention plugins are defined in `build-logic/convention/`:
- `androidApplication`: Android application setup with common configurations
- `androidLibrary`: Android library module setup
- `androidRoom`: Room database setup
- `androidUnitTest`: Unit test configuration
- `flavour`: Build flavor configuration (fDroid/playStore)
- `androidHilt`: Hilt dependency injection setup
- `obfuscation`: Package name obfuscation for anti-detection

These plugins standardize configuration across all modules. When creating new modules, apply the appropriate convention plugin rather than duplicating configuration.

## Testing

Tests are organized by module:
- Unit tests: `src/test/java/`
- Test utilities: `src/test/java/.../utils/` or `src/test/java/.../testutils/`

### Test Patterns
- Use test data classes (e.g., `ActionTestsData.kt`, `EventTestsData.kt`) to create test fixtures
- Matchers in `Matchers.kt` for custom assertions
- Mock utilities for complex dependencies

### Running Specific Tests
```bash
# Run tests for processing module
./gradlew :core:smart:processing:testFDroidDebugUnitTest

# Run tests for database migrations
./gradlew :core:smart:database:testFDroidDebugUnitTest

# Run tests for overlays
./gradlew :core:common:overlays:testFDroidDebugUnitTest
```

## Important Constraints

### F-Droid Compliance
- F-Droid flavor must not include proprietary libraries
- PlayStore-specific features (Firebase Crashlytics, Google Play Services) are conditionally included based on flavor
- See `smartautoclicker/build.gradle.kts` for conditional plugin application

### OpenCV Licensing
- OpenCV is built without non-free modules (`-DOPENCV_ENABLE_NONFREE=OFF`)
- Only core and imgproc modules are included to minimize APK size
- All OpenCV optimizations are disabled for F-Droid compliance

### Native Library
- The native library must be loaded before any detection operations
- Library name: `smartautoclicker` (loaded via `System.loadLibrary("smartautoclicker")`)
- JNI bindings are in `NativeDetector.kt`
