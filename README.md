<div align="center">

# 🎬 Movura

[![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-%23FFCA28.svg?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Case Study](https://img.shields.io/badge/📘-Case%20Study-00D1FF?style=for-the-badge)](CASE_STUDY.md)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-blue.svg?style=for-the-badge)](https://flutter.dev)

**A modern, dark-themed movie & TV show discovery application built with Flutter, powered by TMDB API and Firebase Backend Services. Experience real-time watchlist synchronization, interactive search, full trailers playback, comprehensive season/episode details, and social authentication — engineered with Clean Feature-First Architecture and Cubit state management.**

[✨ Features](#-features) • [📘 Case Study](CASE_STUDY.md) • [📸 Screenshots](#-screenshots) • [🏗️ Architecture](#-architecture) • [📦 Dependencies](#-dependencies--tech-stack) • [🚀 Getting Started](#-getting-started) • [👤 Author](#-author)

</div>

---

## 🎥 Demo Video & Product Case Study

<div align="center">

[![Main Demo](https://img.shields.io/badge/▶-Main%20Demo-00D1FF?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/playlist?list=PLGHDB4nGr8K0&si=Bro9Uai9p9glcGuQ)
[![Latest Update](https://img.shields.io/badge/🆕-Latest%20Update-FFB869?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/shorts/9LCJqMSuZno?si=b-7WUOXY8B0IUahe)
[![Read Case Study](https://img.shields.io/badge/📘-Read%20Case%20Study-00D1FF?style=for-the-badge)](CASE_STUDY.md)

<sub>**Main Demo** — full app walkthrough &nbsp;•&nbsp; **Latest Update** — showcasing features &nbsp;•&nbsp; **Case Study** — engineering & product blueprint</sub>

</div>

---

## 🎯 Overview

**Movura** is an entertainment discovery and watchlist companion app built with Flutter and backed by **The Movie Database (TMDB) API** and **Firebase Cloud Services**. It delivers a rich, fluid cinematic experience allowing users to:
- Browse trending & top-rated movies and TV series with responsive carousels and rails.
- Search with instant debouncing across movies, series, and people.
- Inspect full movie, TV show, season, episode, and actor credits.
- Stream official trailers in full-screen with YouTube player integration.
- Sync collections in real-time via Cloud Firestore (Favorites, To Watch, Watched, and Watch Now).
- Authenticate via Email/Password or Social logins (Google, Apple, Facebook).

---

## 📘 Product & Engineering Case Study

> 💡 **Interested in the product vision, architectural decisions, and future AI/Social community roadmap?**  
> Check out the complete [**Movura Product Case Study (`CASE_STUDY.md`)**](CASE_STUDY.md) for a deep dive into the product philosophy and engineering breakdown.

### 🌟 Highlights from the Case Study:
- 🎯 **The Vision**: Centralizing Movies, TV Shows, Anime, and Regional Productions (Arabic, Asian, Western) into a single unified tracking experience.
- 🏗️ **Architectural Blueprint**: Clean Feature-First Architecture, `flutter_bloc` Cubits, `get_it` DI, and Retrofit REST serialization.
- 🔍 **Engineering Trade-offs & Analysis**: Codebase strengths, performance optimizations, and gap analysis (offline caching, push notifications).
- 🔮 **Future Roadmap**: Transforming Movura into an interactive **Social Community Hub** with episode discussions, user feeds, and **LLM-Powered AI Recommendations**.

👉 **[Read the Full Movura Case Study Document ➔](CASE_STUDY.md)**

---

## ✨ Features

### 🏠 Home Screen & Exploration
- **Spotlight & Category Carousels**: Interactive hero banners showcasing popular and trending media with animated dot indicators.
- **Dynamic Content Rails**: Isolated Cubits backing horizontal rails for *Trending Now*, *Top Rated Movies*, and *Top Rated TV Series*.
- **Side Navigation Drawer & Bottom Bar**: Seamless jumping between Home, Discovery, Genre Filters, Actor Directories, Library, and Profile.
- **Sliver Scaffold**: Smooth collapsible app bar with custom neon cyan & gold accents.

### 🔍 Search & Multi-Discovery
- **Debounced Multi-Search**: Real-time unified search across TMDB's `search/multi` (movies, TV shows, and celebrities) with an 800ms debounce controller.
- **Paginated Category Discovery**: Dedicated infinite-scroll screens for Movies, TV Series, and People.
- **Discover by Genre**: Genre ID filtering for personalized movie and TV show recommendations.

### 🎞️ Rich Movie & TV Series Details
- **Glassmorphic Hero Header**: Backdrop artwork with frosted glass cards presenting TMDB score ratings, release dates, age certifications, and runtime.
- **Movie Financials & Specs**: Budget, box-office revenue formatting, status indicators, and production company logos.
- **TV Series & Franchise Specs**: Season/episode counts, average episode runtimes, network badges, and horizontal season lists.
- **Media Tabs**:
  - **About**: Cast & crew profiles, production networks, backdrops/posters photo galleries, and official video trailers.
  - **Reviews**: User reviews with relative timestamps (`timeago`) and rating star indicators.
  - **Similar Content**: Algorithmic recommendations to discover related titles.
- **Seasons & Episode Explorer**:
  - **All Seasons**: Full season overview with episode counts.
  - **Season Details**: Episode breakdowns with air dates, stills, and runtimes.
  - **Episode Details**: Individual episode storyline, guest stars, and crew profiles.
- **Watch Providers**: Real-time streaming platform availability (Netflix, Prime Video, Disney+, Apple TV) with direct deep links.
- **In-App Trailer Player**: YouTube playback in portrait and auto-rotating landscape with controls.

### 👤 Cast & Celebrity Profiles
- Full biography with collapsible expand/collapse text toggle.
- Birthday, place of birth, department, and high-resolution photo gallery.
- Combined movie and TV acting credits horizontal rail.

### 📚 Cloud Library & Watchlist Collections
- **Real-Time Cloud Sync**: Backed by **Cloud Firestore** synced to user authentication documents.
- **4 Dedicated Collections**:
  - 🍿 **Watch Now**: Currently active viewing list.
  - 📌 **To Watch**: Bookmarked titles for future viewing.
  - ✅ **Watched**: Completed watch history.
  - ❤️ **Favorites**: Loved titles list.
- **Watchlist Sheet**: One-tap toggle modal to add/remove titles with instant optimistic UI updates.

### 🔐 Authentication & Profile
- **Firebase Auth**: Secure Email & Password registration, login, and password reset flows.
- **Social Login Primitives**: Google, Apple, and Facebook sign-in handlers.
- **Guest / Skip Mode**: Browse all TMDB catalogs without requiring an immediate account.
- **Profile Screen**: User collection statistics, account management, and secure sign-out.

---

## 📸 Screenshots

### 🚀 Onboarding, Authentication & Navigation
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/splash_screen.png" width="170"/><br/><sub>Splash Entry</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/login_screen.png" width="170"/><br/><sub>Sign In Screen</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/sign_up_screen.png" width="170"/><br/><sub>Sign Up Screen</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/drawer_p1.png" width="170"/><br/><sub>Side Drawer Menu</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/drawer_p2.png" width="170"/><br/><sub>Drawer Options</sub></td>
</tr>
</table>
</div>

### 🏠 Home & Discovery Experience
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/home_p1.png" width="170"/><br/><sub>Home (Spotlight Banners)</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/home_p2.png" width="170"/><br/><sub>Home (Top Rated Movies)</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/home_p3.png" width="170"/><br/><sub>Home (Trending Content)</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/genres_screen.png" width="170"/><br/><sub>Genre Explorer</sub></td>
</tr>
</table>
</div>

### 🔍 Search & Multi-Filtering
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/search_screen.png" width="170"/><br/><sub>Real-Time Search</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/search_filter_p1.png" width="170"/><br/><sub>Search Filters & Sort</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/search_filter_p2.png" width="170"/><br/><sub>Genre Chips Selection</sub></td>
</tr>
</table>
</div>

### 🎬 Movie Details & Media Gallery
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/movie_details_p1.png" width="170"/><br/><sub>Movie Overview</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/movie_details_p2.png" width="170"/><br/><sub>Cast & Crew Rail</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/details_p3.png" width="170"/><br/><sub>Backdrops & Posters</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/details_p4.png" width="170"/><br/><sub>Production & Specs</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/movie_similar_tab.png" width="170"/><br/><sub>Movie Recommendations</sub></td>
</tr>
</table>
</div>

### 📺 TV Series, Anime & Regional Content
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_details_p1.png" width="170"/><br/><sub>TV Show Overview</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_details_p2.png" width="170"/><br/><sub>TV Cast & Networks</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_details_1season_p1.png" width="170"/><br/><sub>Single Season Show</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_details_1season_p2.png" width="170"/><br/><sub>Season Cast & Crew</sub></td>
</tr>
<tr height="10"></tr>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/anime_details.png" width="170"/><br/><sub>Anime Series Details</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_ar_details.png" width="170"/><br/><sub>Localized Content</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/review_tab.png" width="170"/><br/><sub>User Reviews</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/profile.png" width="170"/><br/><sub>User Profile</sub></td>
</tr>
</table>
</div>

### 📑 Season & Episode Explorer
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_season_details_p1.png" width="170"/><br/><sub>Season Overview</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_season_details_p2.png" width="170"/><br/><sub>Season Episodes List</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_season_details_p3.png" width="170"/><br/><sub>Season Stills & Specs</sub></td>
</tr>
<tr height="10"></tr>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_episode_details_p1.png" width="170"/><br/><sub>Episode Storyline</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_episode_details_p2.png" width="170"/><br/><sub>Episode Guest Stars</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/tv_episode_details_p3.png" width="170"/><br/><sub>Episode Crew & Stills</sub></td>
</tr>
</table>
</div>

### 🌟 Celebrity Profiles & Acting Credits
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/person_details_p1.png" width="170"/><br/><sub>Celebrity Biography</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/person_details_p2.png" width="170"/><br/><sub>Filmography & Credits</sub></td>
</tr>
</table>
</div>

### 🍿 Trailer Player, Streaming Providers & Watchlist
<div align="center">
<table>
<tr>
<td align="center" style="padding: 12px;"><img src="screenshots/video_v.png" width="170"/><br/><sub>Trailer Player (Portrait)</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/watch_option_1.png" width="170"/><br/><sub>Streaming Platforms</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/watch_option_p2.png" width="170"/><br/><sub>Provider Deep Links</sub></td>
<td align="center" style="padding: 12px;"><img src="screenshots/library_options.png" width="170"/><br/><sub>Firestore Watchlist Sheet</sub></td>
</tr>
<tr height="10"></tr>
<tr>
<td align="center" colSpan="4" style="padding: 12px;"><img src="screenshots/video_h.png" width="540"/><br/><sub>Trailer Player (Landscape Auto-Rotation)</sub></td>
</tr>
</table>
</div>

---

## 📦 Dependencies & Tech Stack

Every package in Movura is documented below with its version, category, and precise role in the application architecture:

### 🎨 UI & Styling Foundations
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `flutter` | SDK | Core Flutter SDK framework engine |
| `material_ui` | `^1.11.0` | Modern Material 3 design components, styling primitives, and theme design tokens |
| `cupertino_ui` | `^1.1.6` | iOS-styled UI primitives for cross-platform visual consistency |
| `cupertino_icons` | `^2.0.0` | Apple Cupertino icon set for cross-platform widgets |
| `flutter_screenutil` | `^5.9.3` | Responsive layout adaptation ensuring consistent component scaling across all screen sizes |

### ⚡ State Management & Service Locator
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `flutter_bloc` | `^9.1.1` | Predictable state management framework utilizing Cubits to isolate logic from presentation views |
| `get_it` | `^9.3.0` | Service locator dependency injection registry for singletons, web services, repos, and Cubits |

### 🌐 Networking & REST API Layer
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `dio` | `^5.11.1` | HTTP client with support for custom interceptors, authorization tokens, and timeouts |
| `retrofit` | `^4.10.0` | Type-safe REST client generator transforming TMDB API contracts into Dart async methods |
| `pretty_dio_logger` | `^1.4.0` | Pretty HTTP console logger printing formatted network requests, responses, and errors |

### 🔐 Serialization & Environment Setup
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `json_annotation` | `^4.12.0` | Declarative metadata annotations for automated JSON model parsing |
| `flutter_dotenv` | `^6.0.2` | Loading environment variables and secret TMDB API keys from local `.env` files |

### ☁️ Firebase & Backend Services
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `firebase_core` | `^5.1.0` | Firebase project initialization and plugin bootstrap engine |
| `firebase_auth` | `^7.0.1` | Firebase Authentication for Email/Password, Google, Apple, and Facebook sign-in |
| `cloud_firestore` | `^7.1.0` | Real-time NoSQL Firestore database synchronizing user watchlists and collection states |

### 🎬 Media, Video & Image Caching
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `cached_network_image` | `^4.0.7` | High-performance network image loader with disk/memory caching for TMDB poster backdrops |
| `youtube_player_flutter` | `^10.0.1` | Inline and full-screen YouTube player for official movie & TV trailers |

### 🎭 Animations, Indicators & UI FX
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `flutter_animate` | `^4.5.2` | Declarative animation engine for smooth chaining effects on cards and screens |
| `lottie` | `^3.8.2` | Renders smooth vector Lottie animations for splash, empty, and loading states |
| `shimmer` | `^4.0.0` | Shimmer effect placeholders for content loading skeletons |
| `path_drawing` | `^1.0.1` | Path drawing utility for rendering custom SVG/Vector paths in UI components |
| `smooth_page_indicator` | `^3.0.0` | Animated indicator dots for home screen spotlight carousels |
| `expandable_page_view` | `^1.3.0` | PageView widget that dynamically auto-resizes its height to fit tab contents |
| `infinite_scroll_pagination` | `^5.1.1` | Infinite scroll pagination controller for seamless lazy-loading in discovery grids |
| `flutter_rating_bar` | `^4.0.1` | Star rating bar widget for media reviews and title ratings |

### 🛠️ Utilities, Sharing & Formatting
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `intl` | `^0.20.3` | Date, number, and currency formatting for budgets, box office, and release dates |
| `timeago` | `^3.7.1` | Formats raw dates into human-readable relative time strings (e.g., "2 days ago") |
| `url_launcher` | `^6.3.3` | Launch external web links (TMDB pages, streaming providers, external resources) |
| `share_plus` | `^13.3.1` | Native OS share dialog integration to share movie/TV links with friends |

### 📱 App Branding & Device Icons
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `flutter_native_splash` | `^2.4.8` | Native splash screen generator for Android and iOS launch screens |
| `flutter_launcher_icons` | `^0.14.4` | Automated launcher icon generator for creating multi-density app icons |
| `rename` | `^3.1.0` | CLI utility to rename application display name and bundle identifiers |

### 🔧 Dev Dependencies & Code Generation
| Package | Version | Purpose & Usage in Movura |
|:---|:---:|:---|
| `flutter_test` | SDK | Automated unit and widget testing framework |
| `flutter_lints` | `^6.0.0` | Official recommended Flutter linting rules for clean, maintainable code |
| `json_serializable` | `^6.15.2` | Code generator producing JSON serialization and deserialization logic |
| `retrofit_generator` | `^10.3.3` | Code generator producing type-safe Retrofit HTTP client implementations |
| `build_runner` | `^2.17.1` | Unified Dart code generation runner tool |

---

## 🏗️ Architecture

Movura adheres to **Clean Architecture** organized with a **Feature-First** structure:

```
lib/
├── main.dart                          # App initialization (Firebase, dotenv, DI, root MultiBlocProvider)
├── firebase_options.dart              # FlutterFire platform configuration
│
├── core/                              # Shared foundation layer
│   ├── constants/                     # api_constants.dart, app_constants.dart
│   ├── extensions/                    # context, date, money, rating, runtime, routing helpers
│   ├── helpers/                       # validators.dart, video_player.dart
│   ├── models/                        # actor, company, genre, image, poster, review, video models
│   ├── networking/
│   │   ├── api_error_handler.dart     # Centralized Dio and Firebase exception handling
│   │   ├── di.dart                    # GetIt dependency injection registry
│   │   └── dio_factory.dart           # Dio setup with Bearer tokens & pretty logger
│   ├── routing/
│   │   ├── app_router.dart            # onGenerateRoute navigator
│   │   ├── arguments_models.dart      # Type-safe navigation arguments
│   │   └── route_names.dart           # Central route string constants
│   ├── theming/
│   │   ├── app_colors.dart            # Neon-cyan, gold, deep black palette
│   │   ├── app_spacing.dart           # Standardized spacing & sizing tokens
│   │   ├── app_theme.dart             # Dark theme configuration
│   │   ├── text_styles.dart           # Typography (Manrope, Montserrat, Sora)
│   │   └── weights.dart               # Font weight constants
│   └── widgets/                       # Reusable PosterCard system, buttons, skeletons, navigation
│
└── features/                          # Feature modules (data / logic / ui)
    ├── auth/                          # Login, Sign Up, Forgot Password, Social Auth, AuthCubit
    ├── home/                          # Spotlight carousel, trending & top rated rails, Cubits
    ├── search/                        # Multi-search delegate, debounced search Cubit
    ├── discover/                      # Discover movies, TV, people, and genre filters
    ├── movie_details/                 # Movie details, trailers, reviews, similar titles, AboutCubit
    ├── tv_details/                    # TV details, all seasons, season & episode screens, Cubits
    ├── person_details/                # Actor biography, combined credits, PersonDetailsCubit
    ├── library/                       # Watchlist collections (Watch Now, To Watch, Watched, Favorites)
    ├── profile/                       # User profile, statistics, settings, logout
    ├── see_all/                       # Paginated grid for exploring full category rails
    ├── main/                          # MainWrapperScreen with persistent bottom navigation
    └── splash/                        # Animated splash entry screen
```

---

## ⚙️ Code Generation

Movura relies on `build_runner` for generating JSON serialization files and Retrofit REST clients.

```bash
# Run code generation once:
flutter pub run build_runner build --delete-conflicting-outputs

# Or watch continuously for file changes:
flutter pub run build_runner watch --delete-conflicting-outputs
```

---

## 🚀 Getting Started

### 📋 Prerequisites
- **Flutter SDK**: `>=3.14.0` (Latest stable channel recommended)
- **Dart SDK**: `^3.14.0`
- **TMDB Account & API Key**: Obtain from [themoviedb.org](https://www.themoviedb.org/settings/api)
- **Firebase Project**: Created in [Firebase Console](https://console.firebase.google.com/)

### 💻 Installation Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/ahmed-el-bialy/Movura.git
   cd Movura
   ```

2. **Install project dependencies**:
   ```bash
   flutter pub get
   ```

3. **Generate code (models & web services)**:
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```

4. **Configure Environment Variables**:
   Create a `.env` file at the root directory of the project:
   ```env
   TMDB_API_KEY=your_tmdb_api_key_here
   TMDB_READ_TOKEN=your_tmdb_read_access_token_here
   ```

5. **Configure Firebase**:
   Run FlutterFire CLI to link your Firebase project:
   ```bash
   flutterfire configure
   ```

6. **Launch the application**:
   ```bash
   flutter run
   ```

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.

---

## 👤 Author

<div align="center">

**Ahmed El-Bialy**  
*Flutter & Mobile Application Developer*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmedel-bialy/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmed-el-bialy)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ah.elbialy.dev@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@ahmedel-bialy)

📧 **ah.elbialy.dev@gmail.com** • 📱 **+20 10 2212 1573** • 🌐 [Portfolio](https://ahmedel-bialy.framer.website/)

---

⭐ **Star this repository if you find it helpful!**

</div>