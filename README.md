# GRYF 0.3

Prototyp instrumentu ruchowego z prostym interfejsem i syntezą harmoniczną.

## PWA na Androidzie
Umieść katalog `www` na hostingu HTTPS, otwórz adres w Chrome na Androidzie, naciśnij „Zacznij grać” i zaakceptuj dostęp do czujników. Z menu Chrome wybierz „Zainstaluj aplikację” lub „Dodaj do ekranu głównego”.

## APK
Na komputerze z Node.js, Android Studio i Android SDK:
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
W Android Studio wybierz Build → Build APK(s).

## Zakres
Wersja 0.3 ma prosty tryb gry, kalibrację, trzy presety oraz syntezę harmoniczną. Brzmienie jest modelowane elektronicznie, nie oparte na nagraniach prawdziwego kontrabasu. Pizzicato jest uproszczonym transientem. Następny etap powinien skupić się na nagranych próbkach smyczka, dynamice i niezawodnym sterowaniu ruchem na różnych urządzeniach.
