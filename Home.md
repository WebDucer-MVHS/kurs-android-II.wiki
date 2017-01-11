# Themen

- **Fragmente**
- **UnitTests**
	- **JUnit 4**
	- **Android Tests**
	- **UI Tests (Test Recorder)**
- Binding
- Camera / Galery (implizite Intents)
- GPS / Beschleunigungssensor (System Services)
- Widgets
- Internet Zugriff (REST / Sockets)
- Java 8 mit Lambda-Expressions
- Constraint Layout
- Storage Access Framework (Dateizugriff)
- Crash Reporting
- Quick-Actions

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