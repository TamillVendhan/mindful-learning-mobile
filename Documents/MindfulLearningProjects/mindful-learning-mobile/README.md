# Mindful Learning - Mobile App

Flutter mobile application for Mindful Learning - An intelligent study companion that adapts to your emotional state to optimize learning outcomes.

## 🎯 Features

### Core Features
- **Mood Detection**: Real-time emotion recognition via camera (TensorFlow Lite)
- **Adaptive Environment**: Dynamic themes, music, and lighting based on mood
- **Study Sessions**: Pomodoro timer with distraction tracking
- **Smart Notes**: Mood-colored sticky notes and PDF annotation
- **Analytics Dashboard**: Mood-focus correlations and productivity insights
- **Offline-First**: Full functionality without internet, auto-sync when online

### Mood-Adaptive Features
- 🎨 **Theme Adaptation**: Colors adjust to emotional state
- 🎵 **Music Selection**: Curated soundscapes for each mood
- ⏱️ **Smart Timer**: Session duration based on energy levels
- 💡 **Intelligent Alerts**: Context-aware break reminders

## 🛠 Tech Stack

- **Framework**: Flutter 3.16+
- **State Management**: Riverpod
- **Local Database**: Hive
- **ML**: TensorFlow Lite
- **HTTP Client**: Dio with Retrofit
- **Audio**: Just Audio
- **Camera**: camera + google_ml_kit
- **Charts**: FL Chart

## 📦 Installation

```bash
# Get dependencies
flutter pub get

# Generate code (for Hive, Retrofit, etc.)
flutter pub run build_runner build --delete-conflicting-outputs

# Run app
flutter run