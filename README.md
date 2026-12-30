# URBEX RADAR

Polskojęzyczna aplikacja PWA do prywatnego katalogowania miejsc urbexowych.

## Uruchomienie

Aplikacja jest statyczna. Wystarczy udostępnić zawartość repozytorium przez hosting statyczny, np. GitHub Pages. Pliki: `index.html`, `manifest.webmanifest`, `sw.js`.

## Funkcje

- Mapa OpenStreetMap z pinezkami zapisanych obiektów.
- Dodawanie i edycja kart miejsc, kategorii, statusów, współrzędnych GPS, opisów i notatek.
- Dodawanie wielu zdjęć do obiektu. Zdjęcia są zmniejszane do JPEG i zapisywane lokalnie w pamięci przeglądarki.
- Wyszukiwanie i filtrowanie obiektów.
- Eksport i import kopii JSON razem ze zdjęciami.
- Responsywny interfejs mobilny i podstawowy Service Worker.

## Ważne ograniczenia

Dane i zdjęcia są przechowywane wyłącznie w pamięci przeglądarki na danym urządzeniu. Wyczyść pamięć aplikacji dopiero po wykonaniu eksportu kopii. Nie ma jeszcze kont, synchronizacji chmurowej ani współdzielenia danych. Do poprawnego działania geolokalizacji i instalacji PWA wymagany jest HTTPS. Mapa wymaga połączenia z internetem.

Szanuj własność prywatną. Nie wchodź na teren bez zgody właściciela. Przed lotem dronem sprawdź aktualne ograniczenia przestrzeni powietrznej w DroneTower.
