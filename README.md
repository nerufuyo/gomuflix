<img src=".github/banner.jpg" alt="GOMUFLIX printed on a red rubber band and stretched across the banner" width="100%">

# Gomuflix

A movie and TV catalogue on TMDB, built from three Flutter modules that each carry their own tests:

- `module/gomucore`: API, certificate pinning, models, search and watchlist
- `module/gomumovie`: movie use cases, BLoCs and screens
- `module/gomutv`: the same for TV

Movies and TV have their own front page (now playing or on air, popular, top rated) and detail pages with recommendations. One search box and one watchlist cover both.

<img src="screenshot/gomuflix.png" alt="Splash, home, popular, search and watchlist screens" width="100%">

It was made as the project for Dicoding's "Becoming a Flutter Developer Expert" class. There are also screenshots of its [Codemagic build](screenshot/codemagic.png), and of [Crashlytics](screenshot/crashlytics.png) and [Analytics](screenshot/analytics-dash.png), which run on Android only.

## Before you run it

The app only talks to TMDB over a pinned certificate, and the one in the repo expired on 18 November 2022. So first:

1. Save the current certificate of `api.themoviedb.org` over `certificates/certificate.cer`, in PEM format. Without it no lists load.
2. Run `flutter pub get`. The project is from the Dart 2 days (`sdk: ">=2.16.2 <3.0.0"`), so a current Flutter may need some fixes.
3. Run `flutter run`.

For the tests, run `flutter test` inside each folder in `module/`.

`genhtml.perl` is the coverage report tool from LCOV, copyright IBM, under the GPL.
