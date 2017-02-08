# Themen

- **Fragmente**
- **UnitTests**
	- **JUnit 4**
	- **Android Tests**
	- **UI Tests (Test Recorder)**

1. **Internet Zugriff (REST)**
2. **Crash Reporting**
3. **GPS / Beschleunigungssensor (System Services)**
4. **Storage Access Framework (Dateizugriff)**
5. **Binding**
6. **Camera / Galery (implizite Intents)**
7. Java 8 mit Lambda-Expressions
8. Widgets
9. Constraint Layout
10. Quick-Actions

# Weiterführende Links

- [Android Udacity Kurse](https://de.udacity.com/courses/android/)
- [Podcast: Android Fragmented](http://fragmentedpodcast.com/)
- [Podcast: Android Developer Backstage](http://androidbackstage.blogspot.de/)
- [Youtube: Android Developer](https://www.youtube.com/user/androiddevelopers/playlists)

# Kursthemen zum Tag 6

1. Storage Access Framework
2. Android Bindings

## Links

- [Open Files using Storage Access Framework (Android Developer)](https://developer.android.com/guide/topics/providers/document-provider.html)
- [Data Binding Library (Android Developer)](https://developer.android.com/topic/libraries/data-binding/index.html)
- [Using data binding in Android (Vogella)](http://www.vogella.com/tutorials/AndroidDatabinding/article.html)
- [How to Use Android Data Binding (Developer.com)](http://www.developer.com/ws/android/programming/how-to-use-android-data-binding.html)

# Kursthemen zum Tag 5

1. Positionsbestimmung (GPS/Glonas/WLAN)
2. Kammera und Gallery-Zugriff
3. Annäherungssensor-Zugriff

## Links
- [Location and Maps (API Guides)](http://developer.android.com/guide/topics/location/index.html)
- [Location Strategies (API Guides)](http://developer.android.com/guide/topics/location/strategies.html)
- [Android Location API (Vogella)](http://www.vogella.com/tutorials/AndroidLocationAPI/article.html)
- [Take a Photo with the Camera App (Training)](http://developer.android.com/training/camera/photobasics.html#TaskCaptureIntent)
- [Android Camera API (Vogella)](http://www.vogella.com/tutorials/AndroidCamera/article.html)
- [Sensors Overview (Guide)](http://developer.android.com/guide/topics/sensors/sensors_overview.html)

# Kursthemen zum Tag 4
- Internetverbindung herstellen und Inhalte laden / parsen.
- Versenden einer Email mit Anhang

## Links

- [Connecting to the Network (Android Developer)](http://developer.android.com/training/basics/network-ops/connecting.html)
- [Managing Network Usage (Android Developer)](http://developer.android.com/training/basics/network-ops/managing.html)
- [Parsing XML Data (Android Developer)](http://developer.android.com/training/basics/network-ops/xml.html)
- [Android XML Processing with the XmlPullParser (Vogella)](http://www.vogella.com/tutorials/AndroidXML/article.html)
- [Android Networking (Vogella)](http://www.vogella.com/tutorials/AndroidNetworking/article.html)
- [JSON in Android (Vogella)](http://www.vogella.com/tutorials/AndroidJSON/article.html)

### Alternative clients

- [OkHttp](http://square.github.io/okhttp/)
- [Retrofit (REST API) Client](https://square.github.io/retrofit/)

# Kursthemen zum Tag 3

- Crash Reporting
	- ACRA mit E-Mail Anbindung
- Fravours

## Links
### Crash Reporting
- [Crashlytics von Fabric (Twitter)](https://fabric.io/kits/android/crashlytics)
- [Firebase Crash Reporting (Goolge)](https://firebase.google.com/docs/crash/)
- [ACRA [Application Crash Reportign for Android]](http://www.acra.ch/)
	- [Acralyser (Backend für ACRA)](https://github.com/ACRA/acralyzer)
	- [Tracepot (Backend für ACRA)](http://www.tracepot.com/)
- [Hockey App (Microsoft)](https://www.hockeyapp.net/features/crashreports/)

### Flavours

- [Configure Build Variants](https://developer.android.com/studio/build/build-variants.html)
- [Using Android Content Providers With Multiple Package Names](http://www.kevinrschultz.com/blog/2014/03/23/using-android-content-providers-with-multiple-package-names/)

# Kursthemen zum Tag 2

- Tests
	- Monkey Runner
	- Lokale Tests mit JUnit4
	- Lokale Tests mit Mockito
	- Instrumentalisierte Tests aus dem Emulator / Gerät für Content Provider
	- Instrumentalisierte Tests für UI mit Espresso

## Monkey Runner

```bash
adb shell monkey -p de.mvhs.android.zeiterfassung -v 2000
```

- `-p` ist der Package-Name der App, die getestet werdeb soll
- `-v` gibt die Anzahl der Aktiones des _Affen_

## Links

- [JUnit4 - Getting Started](https://github.com/junit-team/junit4/wiki/Getting-started)
- [Tutorials zu Android (auch Testing von Lars Vogel)](http://www.vogella.com/tutorials/android.html)
- [Getting Started with Testing (Google)](https://developer.android.com/training/testing/start/index.html)
- [Building Local Unit Tests (Google)](https://developer.android.com/training/testing/unit-testing/local-unit-tests.html)
- [Testing Your Content Provider (Google)](https://developer.android.com/training/testing/integration-testing/content-provider-testing.html)
- [Testing UI for a Single App (Google)](https://developer.android.com/training/testing/ui-testing/espresso-testing.html)

# Kursthemen zum Tag 1

- Fragmente

## Hausaufgabe Tag 1

- Bearbeitungsmöglichkeit für die Einträge aus der geteilten Ansicht im Querformat

## Links

- [Building a Dynamic UI with Fragments (Training)](http://developer.android.com/training/basics/fragments/index.html)
- [Supporting Tablets and Handsets (Guide)](http://developer.android.com/guide/practices/tablets-and-handsets.html)
- [Fragments (Guide)](http://developer.android.com/guide/components/fragments.html)
- [Fragment (API Reference)](http://developer.android.com/reference/android/app/Fragment.html)
- [Vogella: Android supporting different screensize](http://www.vogella.com/articles/AndroidDifferentScreensize/article.html)
- [Vogella: Fragments](http://www.vogella.com/tutorials/Android/article.html#components_fragments)

# Allgemein

## Links

### Design
- [Android Asset Studio](http://romannurik.github.io/AndroidAssetStudio/)

### Emulator
- [Genymotion](http://www.genymotion.com/)