# Incipit for Android

The native Android client for [Incipit](https://github.com/isworking/incipit) —
a content-addressed ebook library format — built with Kotlin + Jetpack
Compose on the shared Rust core (`incipit-ffi` over UniFFI).

## Status: scaffold

The Gradle/Compose skeleton is in place; the full client mirrors Google
Play Books' reader:

- Library: cover grid, sort/filter, full-text search
- Reader: paginated chapters with Play Books–style page-turn animation
- TOC drawer, bookmarks, reading progress
- Day / sepia / night themes, typography controls
- EPUB import via the system file picker, export

## Build

Open in Android Studio, or:

```
./gradlew :app:assembleDebug   # gradle wrapper lands with the first real build
```

The `incipit-ffi` AAR (Rust core via UniFFI) will be wired in during the
first client milestone — see the
[incipit](https://github.com/isworking/incipit) repository.
