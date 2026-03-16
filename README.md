# android_TV_task
# Video Grid Player for Android TV & Phone

An Android app that displays a grid of video items with thumbnails and titles, and plays them full‑screen using Media3 (ExoPlayer). Optimized for both phones and Android TV with D‑pad navigation and focus scaling.

## Features
- Home screen with 6+ video items (grid layout)
- Thumbnail + title per item
- Focus scaling for TV navigation
- Full‑screen video playback with Media3 (ExoPlayer)
- Remote control support (play/pause/stop/back)
- Efficient buffering and memory management

## Build / Run Instructions

### Prerequisites
- Android Studio (latest stable)
- Android SDK API 21 or higher

### Steps
1. Clone the repository:  
   `git clone `
2. Open the project in Android Studio.
3. Sync the project (File → Sync Project with Gradle Files).
4. Connect a device (or start an emulator) with API 21+.
5. Click the **Run** button (green triangle).


## Performance Optimizations
- **ExoPlayer (Media3)** handles adaptive buffering and reduces latency.
- Player resources are released in `onPause`/`onStop` to avoid memory leaks.
- RecyclerView with view holder pattern minimizes layout inflation.
- Glide caches thumbnails, reducing network calls.
- Focus scaling uses `stateListAnimator` – hardware accelerated.
- Tested on low‑end emulator (API 21, 512 MB RAM) – smooth playback.

## Device Testing
- **Phone**: Google Pixel 4 (API 30) – touch navigation works.
- **Android TV**: 720p TV emulator (API 30) – D‑pad navigation, focus scaling, remote control all functional.



## License
[MIT](LICENSE)
