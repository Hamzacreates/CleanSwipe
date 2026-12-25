# 🃏 CleanSwipe

**Clean up your photo library one swipe at a time.**
Swipe right to keep 💚, swipe left to queue for delete 🗑️.

---

## ✨ Features

- 👉 **Swipe to sort** with spring physics, haptics and a stacked card deck
- 🎉 **Swipe effects:** a flower fountain for Keep, a shape burst for Delete
- ⚡ **Quick 20:** a short random round
- 🐘 **Space Hogs:** your 50 largest unsorted photos
- 📁 **Album decks:** Camera, Screenshots, Downloads and more
- ↩️ **Multi-step undo** for the current deck
- 🧺 **Review queue** before anything moves to trash
- 📊 **Progress screen:** reviewed, kept, queued and moved to trash
- 💾 **Saved progress** between launches

## 🎨 Design

- Material 3 Expressive shapes and components
- Dynamic color from your wallpaper
- Light and dark mode, following the system
- Google Sans Flex with rounded styling

## 🔒 Privacy and Safety

- 📱 Everything stays on your device
- 🌐 No internet permission
- ♻️ Photos go to Android's system trash after you confirm
- ⏳ Trashed photos are recoverable for about 30 days, and use storage until the trash is emptied

## 🛠️ Tech Stack

| Part | Used |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 1.5.0 |
| Architecture | ViewModel + StateFlow |
| Images | Coil 3 |
| Media access | MediaStore |
| Storage | SharedPreferences |

## 📋 Requirements

- Android 12 or newer (API 31+)
- Android Studio with the Android 37.1 SDK
- Gradle 9.4.1 or newer

## 🚀 Build

1. Open the `CleanSwipe` folder in Android Studio.
2. Wait for Gradle sync to finish.
3. Choose **Build → Build APK(s)**.
4. Install the APK and allow photo access.

## 📂 Project Structure

```
app/src/main/
├── AndroidManifest.xml
├── res/font/gsflex.ttf
└── java/com/example/pixelcull/
    ├── MainActivity.kt
    ├── domain/TriageState.kt
    ├── data/MediaRepository.kt
    └── ui/
        ├── Theme.kt
        ├── Effects.kt
        ├── Deck.kt
        └── TriageViewModel.kt
```

## 🗺️ Roadmap

- [ ] ⚙️ Settings for theme and color style
- [ ] 🔍 Pinch to zoom and photo details
- [ ] 🏁 Session summary
- [ ] 🗄️ Room database
- [ ] 🎬 Video support
- [ ] 📐 Tablet and foldable layouts

## 🙏 Credits

Font: **Google Sans Flex**, under the SIL Open Font License.
