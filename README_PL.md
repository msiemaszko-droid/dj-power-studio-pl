# DJ POWER STUDIO PL — wersja mobilna PWA

## Co zawiera
- Dwa niezależne decki do odtwarzania plików audio z iPhone'a.
- Crossfader A/B.
- Pięciopasmowy korektor Web Audio API.
- Głośność master, tempo 50–150%.
- Echo i pogłos.
- Analizator widma i miernik sygnału.
- Gotowe presety: Impreza, Mocny bas, Klub, Czysty dźwięk.
- Manifest i service worker do instalacji jako PWA.

## Jak uruchomić
Ta paczka jest źródłem aplikacji. Żeby Safari mogło ją zainstalować jako PWA, pliki muszą być opublikowane pod adresem HTTPS. Samo otwarcie pliku HTML z archiwum nie daje instalacji PWA.

1. Rozpakuj ZIP.
2. Umieść zawartość folderu na hostingu obsługującym HTTPS (np. GitHub Pages).
3. Otwórz adres strony w Safari na iPhonie.
4. Wybierz Udostępnij → Dodaj do ekranu początkowego.

## Ograniczenia
- iOS/Safari może ograniczać odtwarzanie audio w tle i usypiać stronę; PWA nie jest odpowiednikiem natywnej aplikacji.
- Użytkownik musi sam wybrać pliki audio w selektorze iOS. Dostęp zależy od lokalizacji plików i uprawnień.
- Spotify, Apple Music i YouTube nie mogą być przechwytywane i przetwarzane przez tę aplikację.
- Zmiana prędkości przez HTMLMediaElement może również zmieniać wysokość dźwięku; to nie jest profesjonalny key-lock.
- To wersja 0.1 do testów. Wymaga sprawdzenia na konkretnym iPhonie i Safari.
