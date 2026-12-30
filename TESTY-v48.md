# Testy FuelTracker v48

Wszystkie 13 uruchomionych zestawów przeszło:
- checks.cjs — 71 kontroli aplikacji i zgodności wersji z cache.
- checks-transactions.cjs — naliczanie pojedynczych i mieszanych transakcji, częściowy podział, walidacja, ponawianie zapisu, edycja, usunięcie, CSV, restart, stare dane, mapowanie OCR i przyjęcie danych zdalnych. Nowe przypadki: brak wymaganego kosztu, wyczyszczenie błędu po automatycznej sumie, wybór kategorii, zachowanie nazw niestandardowych i usuwanie wyłącznie kolejnych pozycji.
- checks-storage.cjs — 31 kontroli zapisu i aktualizacji.
- checks-sharing.cjs — 20 kontroli modelu współdzielenia.
- checks-pwa.cjs — 14 kontroli aktualizacji PWA.
- checks-entry-viewport.cjs — zmiana wielkości i przesunięcia widoku, obrót, aktywne pole i przeglądarka bez visualViewport.
- checks-i18n.cjs — 23 dotychczasowe kontrole oraz tłumaczenia nowego komunikatu obowiązkowego pola, listy i notatki.
- checks-analytics.cjs — regresje analityki.
- checks-receipt.cjs — 50 kontroli parsera.
- checks-receipt-bp.cjs — 7 paragonów referencyjnych BP, 13 wariantów błędów, tekst regresji odczytu przeglądarkowego oraz mieszane pozycje.
- checks-receipt-ui.cjs — niepewny odczyt, potwierdzanie i ochrona ręcznych zmian, 23 kontrole przepływu OCR.
- checks-circle.cjs — parser Circle K, wiele sztuk, niezgodne sumy i brakujące dane.
- checks-heic-real.cjs — rzeczywisty dekoder HEIC 1280 × 854.

Testy przeglądarkowe lokalnej aplikacji:
1. Widok 390 × 844: krótkie etykiety 12 px, wymagany łączny koszt oznaczony gwiazdką i pogrubieniem 750; pozostałe pola nie są wymagane. Opis skanowania zawiera jedno zdanie.
2. Próba zapisu pustego formularza pokazuje przy koszcie komunikat Łączny koszt (zł) — uzupełnij pole obowiązkowe. Sam koszt pozycji 51,99 zł wylicza całość i usuwa błąd. Sprawdzono też angielski komunikat i etykiety listy.
3. Wybór Myjnia z listy, paliwo 20,72 l × 6,97 zł/l = 144,42 zł oraz koszt pozycji 23,99 zł daje 168,41 zł. Dodanie Parking za 10 zł daje 178,41 zł, usunięcie drugiej pozycji przywraca 168,41 zł. Pierwsza pozycja nie ma przycisku usuwania.
4. Zapis transakcji i ponowne otwarcie edycji zachowuje Myjnię i kwoty. Dane były zachowane również po przejściu do świeżo wczytanego dokumentu z tej samej lokalnej witryny.
5. Historia: przyciski leżą 6 px pod kwotą przy szerokości 390 i 320 px; brak przepełnienia w poziomie. Kwota 168,41 zł jest naliczana w budżecie raz.
6. Widok 390 × 430 symulujący miejsce zajmowane przez klawiaturę: pasek przycisków kończy się na 395 px, w obrębie widocznego ekranu 430 px; pola przewijają się niezależnie (315 px widoczne z 987 px zawartości).

Zrzuty w projekcie: test-assets/v48-form-mobile.jpg i test-assets/v48-history-mobile.jpg.
Ograniczenia: nie testowano fizycznego iPhone'a i jego natywnej klawiatury, aparatu ani synchronizacji dwóch rzeczywistych kont Supabase. W tej wersji nie zmieniano silnika OCR i nie powtarzano rozpoznawania zdjęć BP/Circle K przez silnik; uruchomiono regresje parserów i przepływu formularza. Wyniki rzeczywistych zdjęć są opisane w raporcie v47. Nie testowano publicznej witryny po wdrożeniu.
