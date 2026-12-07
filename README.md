# Incipit for Android

The native Android client for [Incipit](https://github.com/isworking/incipit), a
content-addressed ebook library format. It is a Kotlin and Jetpack Compose
app on the shared Rust core, through `incipit-ffi` over UniFFI.

## Status: scaffold

The Gradle and Compose skeleton is in place. The reader follows the Play
Books reading model:

- Library: cover grid, sort and filter, full-text search.
- Reader: paginated chapters, page turns that follow the drag.
- Table-of-contents drawer, bookmarks, reading progress.
- Day, sepia and night themes; typography controls.
- EPUB import through the system file picker, and export.

## Build

Open the project in Android Studio, or:

```
./gradlew :app:assembleDebug   # the gradle wrapper arrives with the first real build
```

The `incipit-ffi` AAR is wired in during the first client milestone; see the
[incipit](https://github.com/isworking/incipit) repository.
