# Weryfikacja FuelTracker v47

Wszystkie uruchomione zestawy zakończyły się powodzeniem:
- checks.cjs: 71 kontroli aplikacji.
- checks-transactions.cjs: paliwo, wiele pozycji, sama kwota, reszta, grosze, walidacja, edycja, usunięcie, restart, ponawianie, stare wpisy, CSV i przyjęcie danych zdalnych.
- checks-storage.cjs: 31 kontroli zapisu, kopii i aktualizacji.
- checks-sharing.cjs: 20 kontroli modelu współdzielenia.
- checks-pwa.cjs: 14 kontroli aktualizacji.
- checks-i18n.cjs: 23 kontrole języków.
- checks-analytics.cjs: analityka i format poleceń.
- checks-receipt.cjs: 50 kontroli parsera.
- checks-receipt-bp.cjs: 7 przykładów BP, 13 wariantów błędów, regresja odczytu przeglądarkowego i mieszane pozycje.
- checks-receipt-ui.cjs: potwierdzenie niskiej pewności, ochrona zmian ręcznych i 23 kontrole przepływu OCR.
- checks-circle.cjs: Circle K, ilości wielokrotne, niezgodne sumy, brakujące dane, daty i przebieg.
- checks-entry-viewport.cjs: zmiana wysokości, przesunięcie widoku, obrót, aktywne pole i przeglądarka bez visualViewport.
- checks-heic-real.cjs: rzeczywisty dekoder HEIC, obraz 1280 × 854.
- checks-receipt-photo.cjs: rzeczywiste zdjęcie BP, 128,05 zł, 20,62 l, wyliczona cena 6,21 zł/l; niska pewność i potwierdzenie.
- checks-circle-photos.cjs: oba rzeczywiste zdjęcia Circle K. Myjnia: 51,99 zł, 08.12.2026, 26200 km. Paliwo: 319,38 zł, 46,83 l, 6,82 zł/l, 15.12.2026, 26397 km. Na tych zdjęciach silnik nie odczytuje pewnie pogrubionej sumy; suma jest wyliczana z pozycji i wymaga potwierdzenia.

Testy w przeglądarce lokalnej:
- Szerokość 390 px: układ formularza bez przewijania poziomego, 20,72 l × 6,97 zł = 144,42 zł; myjnia 23,99 zł, razem 168,41 zł. Dodanie parkingu 10 zł i usunięcie pozycji aktualizuje sumę. Zapis nalicza budżet dokładnie raz.
- OCR obu przesłanych zdjęć Circle K oraz zdjęcia BP przez przycisk wyboru zdjęcia; dane trafiają do właściwych pól po potwierdzeniu.
- Widok zmniejszony z 390 × 844 do 390 × 430 px: pasek przycisków pozostał w obrębie widocznego ekranu (323–395 px). Dolna notatka była dostępna po przewinięciu pól (236–283 px). Anulowanie działało. Zrzut: test-assets/v47-keyboard-layout.jpg w projekcie.

Ograniczenia: test zmniejszonego widoku jest symulacją miejsca zajmowanego przez klawiaturę. Nie sprawdzono fizycznego iPhone'a, jego aparatu i natywnej klawiatury ani synchronizacji dwóch zalogowanych kont Supabase. Model synchronizacji i przyjęcie rekordu zdalnego przeszły testy automatyczne. Nie zweryfikowano wersji na publicznym serwerze po wdrożeniu.
