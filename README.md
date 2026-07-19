# SpaceUp — Free Up Storage on Your iPhone

SpaceUp is a native iOS app that helps users identify and delete heavy media files — large videos, large photos, duplicates, blurry pictures, and content from WhatsApp and Instagram — directly from the device, with zero uploads and no account required.

---

## Features

### Home (Dashboard)
- Real device storage breakdown via `FileManager` (used, free, photos & videos, other)
- Animated donut chart showing storage usage
- "You can free up to X" banner based on scanned content
- **Quick Clean** cards for instant access to each category
- Pull to refresh triggers a full re-scan

### Quick Clean Categories

| Card | What it shows |
|---|---|
| **Large Videos** | Videos over 100 MB, sorted largest first |
| **Large Photos** | Photos only (no videos) over 10 MB, sorted largest first |
| **AI Cleanup** | Duplicates + blurry photos with a 40% space-free suggestion |
| **All Gallery** | Every photo and video, sorted largest first |
| **WhatsApp** | Media saved in the WhatsApp album (shown only if app is installed) |
| **Instagram** | Media saved in the Instagram album (shown only if app is installed) |

### AI Cleanup
- Detects **duplicate photos** by comparing resolution, file size, and creation date
- Detects **blurry photos** using Core Image edge detection (`CIEdges` + `CIAreaAverage`) on 100×100 thumbnails of the 150 largest photos
- Calculates total photo/video size and **auto-selects items to delete until 40% of space is freed**
- Three tabs: All / Duplicates / Blurry
- Each item shows a DUP or BLUR badge

### Media Grid
- 3-column thumbnail grid with lazy loading
- **Select All** button visible in the top bar
- **Long press** (1 second) activates multi-selection mode with haptic feedback
- Filter panel with: media type, size, date range, sort order
- Active filter chips with one-tap clear
- Size filter chips (e.g. >100 MB, >500 MB) for quick refinement
- Pull to refresh reloads the current mode

### Asset Detail View
- Full-resolution image preview
- Real filename from `PHAssetResource`
- Real FPS for videos via `AVFoundation`
- Favorite toggle (writes back to Photos library via `PHAssetChangeRequest`)
- Select / Keep buttons
- Metadata: size, duration, resolution, creation date, favorite status

### Confirmation & Success
- Confirmation sheet shows count and total size before deletion
- Success screen shows space freed and triggers App Store review request after 2 seconds

### Statistics
- **Freed by SpaceUp** hero card — all-time total bytes freed, file count, session count, first cleanup date
- Bar chart of the last 12 cleanup sessions
- Session list with date, size freed, and file count
- Trash button to clear history
- Current gallery stats: photo count, video count, screenshot count, photos & videos size
- Cleanup opportunities breakdown (large videos, large photos, screenshots)
- Potential reclaimable space banner
- Pull to refresh re-scans the gallery

### Settings
1. **Permissions** — current gallery access status, change selected photos (limited access), open iOS Settings
2. **Preferences** — toggle to protect favorites from auto-selection
3. **App Store** — rate the app, share, view on App Store
4. **Privacy & Security** — privacy guarantees displayed
5. **About** — version and build number

### Tips
- Accordion-style tips sheet accessible from the Dashboard
- 8 tips covering: watched videos, screenshots, duplicates, bursts, large photos, old media, iCloud Photos, Recently Deleted

---

## Architecture

The project follows **MVVM** with a service layer:

```
App/
  CleanGalleryApp.swift       — @main entry point
  ContentView.swift           — permission gate + MainTabView (5 tabs)
  AppState.swift              — cross-tab navigation (ObservableObject)

Models/
  MediaAsset.swift            — PHAsset wrapper (ObservableObject, @Published thumbnail/selection/favorite)
  FilterOptions.swift         — FilterOptions struct + GridMode / SizeFilter / DateFilter / SortOrder enums

Services/
  PhotoLibraryService.swift   — all PhotoKit fetches (Task.detached), blur detection, deletion
  DeletionHistoryService.swift — UserDefaults-backed deletion log (@MainActor singleton)
  SubscriptionManager.swift   — StoreKit 2 subscription handling (ready, hidden from tab bar)

ViewModels/
  DashboardViewModel.swift    — storage stats, scan, formatting
  MediaGridViewModel.swift    — asset list, selection, deletion, filter application
  FilterViewModel.swift       — pending vs applied filters, live count with cancellable Task
  AICleanupViewModel.swift    — duplicate + blur scan, 40% suggestion, tab filtering

Views/
  DashboardView.swift         — home screen
  MediaGridView.swift         — shared grid for all GridMode cases
  AICleanupView.swift         — dedicated AI Cleanup screen
  AssetDetailView.swift       — full-screen asset detail
  FilterView.swift            — filter sheet
  ConfirmationView.swift      — deletion confirmation sheet
  SuccessView.swift           — post-deletion success screen
  StatsView.swift             — historical + current statistics
  SettingsView.swift          — app settings
  PermissionView.swift        — permission request / limited-access guidance
  TipsView.swift              — accordion tips sheet
  SubscriptionView.swift      — in-app subscription (hidden, ready for activation)

Components/
  MediaCard.swift             — thumbnail card with selection overlay and long-press
  QuickCleanCard.swift        — dashboard category card (ScaleButtonStyle, scroll-safe)
  BottomActionBar.swift       — sticky delete bar shown when items are selected

Theme/
  AppTheme.swift              — colors, gradients, corner radii, ScaleButtonStyle
```

---

## Technical Stack

| | |
|---|---|
| Language | Swift 5.9 |
| UI | SwiftUI |
| Photos | PhotoKit (`PHAsset`, `PHImageManager`, `PHAssetChangeRequest`) |
| Video metadata | AVFoundation |
| Blur detection | Core Image (`CIEdges`, `CIAreaAverage`, `CIContext`) |
| Subscriptions | StoreKit 2 (`Product`, `Transaction`, `AppStore.sync`) |
| Persistence | UserDefaults (deletion history) |
| Minimum iOS | 16.0 |
| Architecture | MVVM + Service layer |
| Concurrency | Swift async/await, `Task.detached` for PhotoKit, `@MainActor` ViewModels |

---

## Project Setup

### Requirements
- Xcode 15+
- iOS 16.0+ deployment target
- Apple Developer account (for device builds and App Store)

### Running locally
1. Open `CleanGallery.xcodeproj` in Xcode
2. Select your development team in **Signing & Capabilities**
3. Build and run on a real device (photo library access does not work in the Simulator)

### Before publishing to the App Store

#### 1. App Store ID
In `SettingsView.swift`, set your real App Store ID:
```swift
private let appStoreID: String? = "123456789"   // replace with your ID
```
This enables the Share App and View on App Store buttons.

#### 2. Subscription product
In `SubscriptionManager.swift`, confirm the product ID matches what you created in App Store Connect:
```swift
static let monthlyProductID = "br.com.spaceupsimples.monthly"
```
Steps in App Store Connect:
- Go to your app → In-App Purchases → Create → Auto-Renewable Subscription
- Product ID: `br.com.spaceupsimples.monthly`
- Price: $0.99/month (Tier 1)
- Add a subscription group

To re-enable the subscription tab, uncomment in `ContentView.swift`:
```swift
SubscriptionView()
    .tabItem { Label("Pro", systemImage: "crown.fill") }
    .tag(4)
```

#### 3. Privacy Policy & Terms of Service
Required by Apple for subscription apps. Add URLs to `SubscriptionView.swift` in the `legalText` section.

---

## Permissions (Info.plist)

| Key | Purpose |
|---|---|
| `NSPhotoLibraryUsageDescription` | Read and delete photos/videos |
| `NSPhotoLibraryAddUsageDescription` | Write access for library changes |
| `PHPhotoLibraryPreventAutomaticLimitedAccessAlert` | Suppresses the iOS automatic "select more photos" prompt — the app handles this in `PermissionView` |
| `ITSAppUsesNonExemptEncryption` | `false` — no custom encryption; skips export compliance questionnaire on App Store submission |
| `LSApplicationQueriesSchemes` | `whatsapp`, `instagram` — needed for `canOpenURL` checks to show/hide those Quick Clean cards |

---

## Key Design Decisions

**No mocked data** — every number shown (storage used, video sizes, photo sizes, duplicates, blur scores) comes from a real device API call. Nothing is estimated or hardcoded.

**Background fetches** — all PhotoKit operations run inside `Task.detached(priority: .userInitiated)` to avoid blocking the main thread. ViewModels are `@MainActor` so UI updates are always on the main thread.

**Duplicate detection** — two photos are considered duplicates if they share the same resolution, file sizes within 10% of each other, and creation dates within 60 seconds.

**Blur detection** — edge intensity is measured on 100×100 thumbnails using Core Image. A score below 12 (out of 255) is classified as blurry. Processing is capped at the 150 largest photos to keep scan time under ~30 seconds.

**Scroll-safe cards** — `QuickCleanCard` uses `ScaleButtonStyle` instead of a manual `DragGesture`, letting SwiftUI's gesture system correctly distinguish taps from scroll gestures.

**Favorite protection** — assets marked as favorites are never auto-selected for deletion (controlled by `showFavoritesWarning` in `AppStorage`).

**Deletion history** — every successful deletion is recorded to `UserDefaults` with date, bytes freed, and file count. This is the data source for the Stats tab history section.
