# QueimAqui (ChamaSegura)

An Android application to register and manage controlled burn requests in Portugal. The app enables users to create burn requests, check request history, view pending approvals, and visualize burn locations on a map. It integrates with a backend API and uses Google Maps for geolocation and mapping.

## Features
- User authentication and session management
- Create new burn requests with location and details
- View personal and county burn history
- Manage pending burn requests (for privileged users)
- Map view with burn information
- Profile management and password change/reset
- Onboarding screens and localized strings (PT)

## Tech Stack
- Kotlin + AndroidX (ViewBinding, ViewModel, LiveData)
- Navigation Component (SafeArgs)
- Retrofit + OkHttp (Gson + Scalars converters)
- Room (runtime, ktx)
- Google Play Services: Maps & Location
- Glide for image loading

## Project Structure
- `app/src/main/java/com/example/chamasegura`: Kotlin sources (fragments, viewmodels, repositories, utils)
- `app/src/main/res`: resources (layouts, drawables, values, navigation)
- `app/src/main/AndroidManifest.xml`: permissions, activities, and Google Maps key placeholder

## Requirements
- Android Studio Giraffe+ (or newer)
- Android SDK 24+
- Google Maps API key
- Backend API available (default endpoints configured in code)

## Getting Started
1. Clone the repository.
2. Open the project in Android Studio.
3. Create a `keys.properties` file at the project root based on `keys.example.properties` and set:
   - `MAP_TOKEN=your_google_maps_api_key`
4. Sync Gradle.
5. Run the app on a device/emulator with Google Play Services.

## Environment & Secrets
- Secrets are provided via `keys.properties` and injected into the manifest using `manifestPlaceholders`.
- Do NOT commit `keys.properties` or any signing keys. A `.gitignore` is provided to prevent leaks.

## API Endpoints
The app references base URLs in `RetrofitInstance`:
- `https://queim-aqui-api.vercel.app/api/` (primary)
- `https://json.geoapi.pt/` (Geo API)

If your backend URL differs, update the base URL(s) accordingly in the Retrofit setup.

## Build & Dependencies
Key dependencies include (see Gradle files for versions):
- `androidx.lifecycle:lifecycle-livedata-ktx`
- `androidx.lifecycle:lifecycle-viewmodel-ktx`
- `androidx.navigation:navigation-fragment-ktx`
- `com.squareup.retrofit2:retrofit`, `converter-gson`, `converter-scalars`
- `com.squareup.okhttp3:logging-interceptor`
- `androidx.room:*`
- `com.google.android.gms:play-services-maps`, `play-services-location`
- `com.github.bumptech.glide:glide`

## Permissions
Declared in `AndroidManifest.xml`:
- Location: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`
- Network: `INTERNET`
- Storage: `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` (consider removing or using scoped storage if not strictly required)

## Internationalization
- Portuguese strings are available under `app/src/main/res/values-pt/strings.xml`.

## Contributing
1. Fork the repository
2. Create a feature branch
3. Commit changes with clear messages
4. Open a Pull Request describing your changes

## License
Add a license of your choice (e.g., MIT) to `LICENSE` if you intend to open-source.

## Notes & Recommendations
- Remove duplicate Gradle dependencies if not needed (Retrofit and Material appear multiple times).
- Consider enabling ProGuard/R8 for release builds and defining rules in `proguard-rules.pro`.
- Replace `jcenter()` repositories (deprecated) with `mavenCentral()`.
- Ensure backend URLs and security (JWT handling) align with your deployment.
- Verify that storage permissions are necessary; prefer scoped storage on newer Android versions.
