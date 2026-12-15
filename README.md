# MovieBox

**A modular Android movie discovery application built with Kotlin, MVVM and Clean Architecture.**

MovieBox is an independent Android engineering project originally developed in 2020 to explore maintainable mobile architecture, separation of concerns, reactive data flows, persistence and REST API integration.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## Screenshots

<p align="center">
  <img src="images/1st.png" width="30%" alt="MovieBox screenshot 1"/>
  <img src="images/2nd.png" width="30%" alt="MovieBox screenshot 2"/>
  <img src="images/3rd.png" width="30%" alt="MovieBox screenshot 3"/>
</p>

## Features and engineering highlights

- Movie discovery and movie detail screens using The Movie Database (TMDB).
- Domain use cases for now-playing, popular, trending, top-rated and upcoming movies; some UI integrations remain in the original backlog.
- Modular MVVM and Clean Architecture with repository abstractions.
- Room persistence, reactive data flows and lifecycle-aware UI components.
- WorkManager-based background processing and movie notifications.
- Material UI, dark theme and Hindi localization.
- Unit and instrumentation test sources, with GitHub Actions and CircleCI configurations.

## Architecture

![Original MovieBox architecture diagram](images/architecture.png)

The project separates UI, presentation, business rules, data coordination and infrastructure into Gradle modules.

| Module | Responsibility |
| --- | --- |
| `app` | Android application, screens, UI binding and dependency wiring |
| `presentation` | Presentation logic and ViewModels |
| `domain` | Business models, repository contracts and use cases |
| `data` | Repository implementations and data coordination |
| `remote` | REST API integration, network models and mapping |
| `local` | Local persistence |

## Technology stack

| Area | Technologies |
| --- | --- |
| Language | [Kotlin](https://kotlinlang.org/) |
| Architecture | MVVM, Clean Architecture, Repository pattern |
| UI | XML, Material Design, Data Binding, View Binding, RecyclerView, DiffUtil |
| State and lifecycle | ViewModel, LiveData, RxAndroid |
| Dependency injection | [Dagger 2](https://github.com/google/dagger) |
| Networking | [Retrofit](https://github.com/square/retrofit), [OkHttp](https://github.com/square/okhttp), Gson |
| Persistence | [Room](https://developer.android.com/training/data-storage/room) |
| Background work | [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) |
| Images and logging | [Picasso](https://github.com/square/picasso), Timber |
| Testing | Mockito, unit tests and Android instrumentation tests |
| CI | GitHub Actions, CircleCI |

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/DevAnuragGarg/MovieBox.git
   ```

2. Open the project in Android Studio.
3. Review the existing Gradle and Android SDK configuration. The original project targets a minimum SDK of 21.
4. Obtain a TMDB API key from [TMDB](https://developer.themoviedb.org/docs/getting-started) and replace the `TMDB_KEY` placeholder locally in [Constants.kt](app/src/main/java/com/intact/moviesbox/util/Constants.kt).
5. If Firebase functionality is needed, supply your own Firebase configuration instead of the placeholder key in `app/google-services.json`.
6. Sync Gradle and attempt a debug build. Legacy dependencies may require compatibility updates.

Do not commit real credentials. See [Releases](https://github.com/DevAnuragGarg/MovieBox/releases) for any previously published builds.

## Testing and build status

The repository contains tests for domain use cases, repository implementations, ViewModels and Android UI components. CI configuration files are retained for reference. Current build compatibility, test results and coverage have not been revalidated.

## Modernization roadmap

Potential future improvements, not claims of completed implementation:

- Jetpack Compose and modern navigation.
- Coroutines, Flow and StateFlow in place of legacy reactive patterns where appropriate.
- Hilt, updated dependencies and current Android build tooling.
- Paging, offline-first behavior and consistent error handling.
- Improved automated testing and CI verification.

## Original development backlog
- making the status bar transparent in movie detail screen
- Work manager for cleaning up the database at particular time
- showing image in the work manager notification
- pagination for all the recycler views
- Handling of error scenarios
- latest dagger changes
- Make api calls as per the language selected
- implementing popular and trending movies section
- left navigation item click implementation
- sealed classes for checking data received and transfer to UI
- implementation of similar movies in movie detail screen
- writing test cases for all the modules and having maximum code coverage 
- https://www.androidhive.info/2020/01/viewpager2-pager-transformations-intro-slider-pager-animations-pager-transformations/


## License
```
Designed and developed by 2020 devanuraggarg (Anurag Garg)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

