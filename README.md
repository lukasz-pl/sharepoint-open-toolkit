# SharePoint Open Toolkit · 0.1.0

> **Prototyp edukacyjny.** Projekt nie jest utrzymywany. Brak wsparcia i planowanych aktualizacji. Używaj tylko fikcyjnych danych.
>
> **Educational prototype.** Unmaintained. No support or updates are planned. Use fictional data only.

## Polski

Otwórz index.html w przeglądarce. Nie wymaga instalacji ani połączenia z Microsoft 365. Formularze działają lokalnie, bez zapisu po przełączeniu modułu.

1. Wybierz Statusy i wpisz nazwę wyróżnianej wartości, np. Gotowe.
2. Zmień tekst podglądu, aby zobaczyć oba warianty. Skopiuj JSON.
3. Na testowej liście SharePoint Online wybierz kolumnę tekstową lub pojedynczego wyboru → Ustawienia kolumny → Formatuj tę kolumnę → Tryb zaawansowany. Zachowaj kopię poprzedniego formatowania. Wklej JSON i wybierz Podgląd.
4. Sprawdź wartości pasujące, pozostałe i puste przed zapisaniem.

Kolumna tworzy kolorową etykietę. Kafelki stosują jeden wspólny adres HTTPS dla kolumny. Szablony oferują cztery przykłady. Terminy eksportują TXT i liczą dni kalendarzowe bez dnia początkowego.

## English

Open index.html locally. The interface is in Polish. No sign-in, build or remote data access is required. Switching tools resets inputs.

Choose Kolumna for text badges, Statusy for a single matching value, Terminy for a date difference in days (TXT), Kafelki for a fixed HTTPS link with the row text, or Szablony for four presets. Copy the JSON, back up existing formatting and use Column settings → Format this column → Advanced mode on a test list. Preview matching, unmatched and blank rows before saving.

## Tests / Testy

Run `node test.cjs` with Node.js 20+. Logic tests only. Browser rendering and SharePoint integration still need manual verification. Independent project, MIT license.

[Microsoft Learn](https://learn.microsoft.com/sharepoint/dev/declarative-customization/column-formatting)
