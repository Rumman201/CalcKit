# CalcKit

An Android calculator for everyday arithmetic, scientific expressions and unit conversion. Try entering `100 + 10%` to see how a percentage depends on the preceding operator. Rotate the device to explore the landscape layout.

## Build and test

Open [Android-Calculator](Android-Calculator/) in Android Studio. Use JDK 17 for Gradle, install Android SDK 34 and select a device or emulator running Android 7.0 (API 24) or later.

```powershell
cd Android-Calculator
.\gradlew.bat testDebugUnitTest assembleDebug
```

The debug APK appears under `app/build/outputs/apk/debug/`. With an emulator running, use `.\gradlew.bat connectedDebugAndroidTest` for device tests.

## Explore the implementation

| Area | Source |
| --- | --- |
| Expression evaluation | [Calculator engine](Android-Calculator/app/src/main/java/com/tamim/calculator/engine/CalculatorEngine.java) |
| Conversion categories and factors | [Unit converter](Android-Calculator/app/src/main/java/com/tamim/calculator/converter/UnitConverter.java) |
| Saved calculations and preferences | [Data layer](Android-Calculator/app/src/main/java/com/tamim/calculator/data/) |
| Portrait and landscape layouts | [Android resources](Android-Calculator/app/src/main/res/) |
| Arithmetic examples | [Unit tests](Android-Calculator/app/src/test/java/com/tamim/calculator/CalculatorTest.java) |

## Project history

This checkout preserves the commit history of [Tamim Shadman’s CalcKit](https://github.com/tamim-shadman/CalcKit). The original package identifier remains `com.tamim.calculator`.
