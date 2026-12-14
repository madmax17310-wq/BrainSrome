# BrainSrome Puzzle Collection

A small collection of colorful, offline-friendly puzzle games.

## Mergebound

An endless number-merging puzzle that runs in a browser with no build step or dependencies.

Open `index.html` in a modern browser. Match equal tiles, make the goal before the move limit runs out, and continue through increasingly challenging levels. Use Hint, Undo, and Restart as needed. Progress, score, best level, and stars save in the browser.

## Numbercraft for Android

A child-friendly math puzzle app designed for roughly ages 7-12. It has 10 distinct games: Target Builder, Number Sequence, Times Tables, Number Bonds, Fraction Finder, Shape Sequence, Odd One Out, Place Value, Balance Beam, and Number Riddle. Each game has its own saved progress and endless levels. Hints teach, and feedback encourages another try.

Open the `android` folder in Android Studio. It uses JDK 17, Gradle 9.6.0, and Android SDK Platform 37. The app works offline and saves progress on the device. It requests no network permission and includes no ads, account sign-in, or analytics SDK.

See [android/README.md](android/README.md) for build setup and play details.

## Web deployment

The Mergebound browser game is hosted on Cloudflare Pages at https://brainsrome.pages.dev. The Pages project is connected to this repository's `main` branch. No build command is required; Cloudflare serves the repository root directly. Production deployments are triggered by pushes to `main`.
