# Karta projektu – LokalHub

*System zarządzania sprzedażą i najmem lokali · Project Charter*

| **Nazwa projektu**          | Wdrożenie systemu LokalHub do zarządzania sprzedażą i najmem lokali |
|-----------------------------|---------------------------------------------------------------------|
| **Nazwa aplikacji / adres** | LokalHub / lokalhub.app                                             |
| **Kod projektu**            | LH-2026                                                             |
| **Klient**                  | Firma deweloperska (3 inwestycje, ok. 400 lokali)                   |
| **Wykonawca**               | Fourstack (B. Arendt, B. Celmer, I. Mierzejek, J. Kalinowski)       |
| **Sponsor projektu**        | Zarząd firmy deweloperskiej                                         |
| **Kierownik projektu**      | Brajan Arendt                                                       |
| **Okres realizacji**        | 01.12.2026 – 23.01.2027                                             |
| **Wersja dokumentu / data** | 1.0 / 28.11.2026                                                    |

## 1. Uzasadnienie biznesowe

Firma prowadzi sprzedaż i najem lokali w arkuszach Excel, mailach i
dokumentach papierowych. Skutkuje to podwójnymi rezerwacjami,
przegapionymi terminami umów najmu, późno wykrywanymi zaległościami oraz
ręcznym, podatnym na błędy raportowaniem cen do portalu dane.gov.pl,
które od 11 września 2025 r. jest obowiązkowe dla wszystkich
deweloperów. Zarząd nie ma bieżącego wglądu w sprzedaż, wpływy i
obłożenie lokali.

Wdrożenie jednego systemu ograniczy straty finansowe, zapewni zgodność z
przepisami i skróci czas pracy administracyjnej.

## 2. Cel główny

Wdrożenie do 23.01.2027 r. aplikacji webowej LokalHub, która zastąpi
arkusze Excel i obsłuży w jednym miejscu sprzedaż, najem, rozliczenia i
zgłoszenia dla wszystkich 3 inwestycji.

## 3. Cele szczegółowe (SMART)

| **Nr** | **Cel**                                                                                                                                        |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------|
| C1     | Do 23.01.2027 r. 100% lokali (ok. 400) przeniesionych z Excela do systemu, a pracownicy działu sprzedaży i najmu pracują wyłącznie w systemie. |
| C2     | W ciągu 3 miesięcy od uruchomienia liczba podwójnych rezerwacji wynosi 0.                                                                      |
| C3     | Od dnia uruchomienia raport cen do dane.gov.pl generowany jest automatycznie codziennie, bez ręcznej pracy.                                    |
| C4     | Od dnia uruchomienia 100% zaległości czynszowych i ratalnych widocznych jest w systemie w dniu terminu płatności.                              |
| C5     | W ciągu 3 miesięcy od uruchomienia liczba telefonów najemców do biura w sprawie płatności i awarii spada o min. 40% dzięki panelowi klienta.   |
| C6     | Do 23.01.2027 r. min. 90% użytkowników wewnętrznych przeszkolonych z obsługi systemu.                                                          |

## 4. Zakres projektu

**W zakresie**

- analiza wymagań i projekt systemu (architektura MVC, baza danych, makiety ekranów),
- budowa aplikacji webowej z modułami: lokale, sprzedaż, cennik i raport dane.gov.pl, najem, rozliczenia, protokoły, zgłoszenia, panel klienta, raporty,
- role i uprawnienia użytkowników,
- przygotowanie środowiska serwerowego (VPS, Windows Server, Cloudflare, monitoring Uptime Kuma),
- migracja danych z arkuszy Excel,
- testy, pilotaż na jednej inwestycji, szkolenia, uruchomienie produkcyjne,
- wsparcie użytkowników w trakcie pilotażu i uruchomienia.

**Poza zakresem**

- płatności online i integracja z bankiem,
- wystawianie faktur i system księgowy,
- natywna aplikacja mobilna,
- strona marketingowa i integracje z portalami ogłoszeniowymi.

## 5. Produkty projektu

| **Produkt**          | **Opis**                                                              |
|----------------------|-----------------------------------------------------------------------|
| Specyfikacja wymagań | Wymagania funkcjonalne i niefunkcjonalne, historyjki użytkownika      |
| Projekt systemu      | Architektura, diagram ERD, diagramy UML, makiety Figma                |
| Aplikacja webowa     | Działający system na serwerze produkcyjnym, kod w repozytorium GitHub |
| Dokumentacja         | Techniczna, administratora i instrukcje użytkownika dla każdej roli   |
| Raport z testów      | Wyniki testów funkcjonalnych, bezpieczeństwa i akceptacyjnych         |
| Raport zamknięcia    | Ocena realizacji celów i wnioski                                      |

## 6. Kamienie milowe

| **Nr** | **Kamień milowy**                       | **Termin** |
|--------|-----------------------------------------|------------|
| M1     | Zatwierdzenie karty projektu, start     | 01.12.2026 |
| M2     | Zatwierdzona specyfikacja wymagań       | 08.12.2026 |
| M3     | Zatwierdzony projekt systemu i makiety  | 15.12.2026 |
| M4     | Gotowa wersja MVP na serwerze testowym  | 08.01.2027 |
| M5     | Zakończone testy i migracja danych      | 15.01.2027 |
| M6     | Zakończony pilotaż na jednej inwestycji | 20.01.2027 |
| M7     | Uruchomienie produkcyjne (go-live)      | 22.01.2027 |
| M8     | Zamknięcie i przekazanie projektu       | 23.01.2027 |

## 7. Interesariusze

| **Interesariusz**  | **Rola / oczekiwania**                                                       |
|--------------------|------------------------------------------------------------------------------|
| Zarząd dewelopera  | Sponsor; finansuje projekt, oczekuje bieżących raportów i zgodności z prawem |
| Dział sprzedaży    | Główni użytkownicy; oczekują prostej obsługi rezerwacji i umów               |
| Opiekunowie najmu  | Użytkownicy; obsługa najemców, umów i protokołów                             |
| Dział techniczny   | Użytkownicy; obsługa usterek, awarii i zmian lokatorskich                    |
| Księgowość         | Użytkownicy; kontrola wpłat i zaległości                                     |
| Najemcy i kupujący | Użytkownicy panelu klienta; szybka informacja i zgłaszanie awarii            |
| Zespół Fourstack   | Wykonawca systemu                                                            |
| Organy zewnętrzne  | Ministerstwo Cyfryzacji (dane.gov.pl), UODO (RODO)                           |

## 8. Zespół projektowy

Wykonawcą jest czteroosobowy zespół Fourstack. Wszyscy członkowie
zespołu pracują jako programiści full-stack: każdy realizuje przypisane
moduły w całości, od bazy danych i logiki (back-end) po ekrany
(front-end). Dzięki temu każdy odpowiada za konkretną część systemu, a
wiedza o kodzie nie skupia się w jednej osobie. Dodatkowo każdy prowadzi
jeden obszar projektu. Kod przed włączeniem do głównej gałęzi przechodzi
przegląd przez inną osobę z zespołu.

| **Osoba**        | **Rola**                       | **Moduły systemu (back-end i front-end)**                                   | **Obszar prowadzony**                                                                                       |
|------------------|--------------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Brajan Arendt    | Kierownik projektu, full-stack | Inwestycje i lokale, cennik i raport dane.gov.pl, użytkownicy i uprawnienia | Zarządzanie projektem: harmonogram, budżet, ryzyka, tablica zadań, kontakt z klientem; architektura systemu |
| Jakub Kalinowski | Full-stack                     | Sprzedaż (klienci, rezerwacje, umowy, transze), raporty i dashboard         | Spójność interfejsu: wspólne komponenty, wygląd, działanie na telefonie                                     |
| Bartek Celmer    | Full-stack, tester             | Zgłoszenia (usterki, awarie, zmiany lokatorskie), protokoły                 | Jakość i wdrożenie: plan i raporty testów, serwer VPS, Cloudflare, Uptime Kuma, Umami, kopie zapasowe       |
| Igor Mierzejek   | Full-stack, analityk           | Najem (najemcy, umowy), rozliczenia, panel klienta                          | Analiza i dokumentacja: specyfikacja wymagań, makiety Figma, diagramy, instrukcje, migracja danych z Excela |

**Strona klienta**

| **Rola**                                     | **Osoba**                      | **Odpowiedzialność**                                                                                                    |
|----------------------------------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Sponsor projektu                             | Członek zarządu klienta        | Zatwierdza kartę projektu, budżet i zmiany zakresu                                                                      |
| Przedstawiciel klienta (właściciel produktu) | Dyrektor ds. sprzedaży i najmu | Przekazuje wymagania, odpowiada na pytania zespołu, akceptuje odbiory etapów, wyznacza pracowników do testów i pilotażu |

## 9. Budżet wstępny

| **Pozycja**                                                         | **Kwota (PLN)** |
|---------------------------------------------------------------------|-----------------|
| B. Arendt – zarządzanie projektem (60 h × 130 zł)                   | 7 800           |
| B. Arendt – programowanie (240 h × 120 zł)                          | 28 800          |
| J. Kalinowski – programowanie (280 h × 120 zł)                      | 33 600          |
| B. Celmer – programowanie (160 h × 120 zł)                          | 19 200          |
| B. Celmer – testy i DevOps (100 h × 100 zł)                         | 10 000          |
| I. Mierzejek – programowanie (160 h × 120 zł)                       | 19 200          |
| I. Mierzejek – analiza, UX/UI, dokumentacja (100 h × 100 zł)        | 10 000          |
| Infrastruktura: VPS, licencje Windows Server, Cloudflare (12 mies.) | 9 600           |
| Narzędzia: Jira, Figma, Gemini Pro                                  | 2 400           |
| Migracja danych i szkolenia                                         | 5 000           |
| Rezerwa na ryzyka (10%)                                             | 14 560          |
| **RAZEM**                                                           | **160 160**     |

## 10. Główne ryzyka (wstępne)

| **Ryzyko**                          | **Poziom** | **Reakcja**                                                 |
|-------------------------------------|------------|-------------------------------------------------------------|
| Opór pracowników przed zmianą       | Wysoki     | Udział użytkowników w testach, szkolenia, pilotaż           |
| Błędy przy migracji danych z Excela | Wysoki     | Czyszczenie danych, migracja próbna, weryfikacja            |
| Zmiana wymagań w trakcie projektu   | Średni     | Formalna procedura zmian, rezerwa czasowa                   |
| Wyciek danych osobowych (RODO)      | Średni     | Role i uprawnienia, HTTPS, hashowanie haseł, kopie zapasowe |
| Zmiana formatu raportu dane.gov.pl  | Średni     | Moduł raportu łatwy do aktualizacji                         |
| Awaria serwera                      | Niski      | Monitoring Uptime Kuma, kopie zapasowe, plan odtworzenia    |

## 11. Założenia i ograniczenia

**Założenia**

- klient udostępni dane z arkuszy Excel i osobę do kontaktu,
- użytkownicy mają dostęp do komputera lub telefonu z przeglądarką.

**Ograniczenia**

- termin zakończenia projektu: 23.01.2027,
- budżet: maks. 160 160 zł,
- zgodność z RODO i ustawą o jawności cen mieszkań.

## 12. Kryteria akceptacji

- wszystkie moduły z zakresu działają zgodnie ze specyfikacją wymagań,
- brak błędów krytycznych w testach akceptacyjnych,
- dane z Excela przeniesione i zweryfikowane przez klienta,
- pozytywny wynik pilotażu na jednej inwestycji.
