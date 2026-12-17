# Gotowy wzór OPZ do wyceny pod MKiDN 2027 (Kultura Cyfrowa / Nowe Media)

> **Aktualizacja:** 2026-12-17 | **Pełny poradnik i widełki:** [MKiDN 2027: Kultura Cyfrowa i Nowe Media](https://www.tech4good.pl/pl/poradniki/mkidn-kultura-cyfrowa-nowe-media-2027-wycena-opz) | **Licencja:** CC BY 4.0

Wzór nadaje się zarówno do szacowania kosztorysu przed 18.01.2027 r., jak i jako załącznik do zapytania ofertowego po otrzymaniu dotacji. Prześlij go na biuro@tech4good.pl, aby otrzymać bezpłatną wycenę szacunkową w 24–48 h.

## Wzór OPZ (gotowy do skopiowania)

```text
OPIS PRZEDMIOTU ZAMÓWIENIA (SZACOWANIE WARTOŚCI / ZAPYTANIE OFERTOWE)
Program Ministra Kultury i Dziedzictwa Narodowego 2027: [Kultura Cyfrowa (digitalizacja zasobów analogowych) / Nowe Media (prototyp, pilotaż AI lub XR)]
Zamawiający: [Nazwa samorządowej instytucji kultury (bez współprowadzenia MKiDN) / fundacji / stowarzyszenia / kościelnej osoby prawnej — a w programie Nowe Media również przedsiębiorcy / MŚP]

1. Cel i zakres zadania:
Wykonanie i uruchomienie [dla Kultury Cyfrowej: cyfrowego archiwum udostępniającego zdigitalizowane zasoby analogowe (bez działań edukacyjnych finansowanych z dotacji MKiDN) / dla Nowych Mediów: prototypu lub pilotażu interaktywnej aplikacji kulturalnej AI/XR], obejmującego:
a) zaprojektowanie architektury informacji, makiet UX/UI i warstwy graficznej spójnej z identyfikacją zadania,
b) wdrożenie publicznego serwisu webowego (RWD/PWA) z [wyszukiwarką fasetową / interaktywną mapą / osią czasu / przeglądarką obiektów 3D lub panoram 360° / modułem interaktywnym AI],
c) przygotowanie intuicyjnego panelu administracyjnego (CMS) umożliwiającego dodawanie, opisywanie (metadane), kategoryzowanie i publikację obiektów cyfrowych bez udziału programisty,
d) migrację i publikację pierwszej partii [np. 300] obiektów cyfrowych przekazanych przez Zamawiającego oraz konfigurację bezpłatnego, otwartego udostępniania zasobów (np. licencje Creative Commons / domena publiczna zgodnie z regulaminem MKiDN).

2. Standardy technologiczne, RODO i prawa autorskie:
a) System zostanie zbudowany wyłącznie w oparciu o otwarte technologie (open source), bez płatnych licencji zamkniętych i bez uzależnienia od jednego dostawcy (vendor lock-in).
b) W ramach wynagrodzenia Wykonawca przeniesie na Zamawiającego autorskie prawa majątkowe wraz z prawem do wykonywania praw zależnych (bez ograniczeń czasowych i terytorialnych) do powstałego oprogramowania, grafik interfejsu i dokumentacji na polach eksploatacji wskazanych w umowie, obejmujących co najmniej pola z art. 50 oraz art. 74 ust. 4 ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych, oraz przekaże kompletny kod źródłowy w repozytorium.
c) System będzie wdrożony na infrastrukturze w EOG w architekturze pozwalającej utrzymać niskie koszty eksploatacji po zakończeniu dofinansowania; przy przetwarzaniu danych osobowych strony zawrą umowę powierzenia (art. 28 RODO).

3. Dostępność cyfrowa (WCAG 2.1 AA):
a) Serwis i wszystkie udostępniane moduły interaktywne muszą być zgodne z ustawą z dnia 4 kwietnia 2019 r. o dostępności cyfrowej (a dla NGO z art. 4 ust. 3 ustawy z 19 lipca 2019 r. i wymogami regulaminu) oraz wytycznymi WCAG 2.1 na poziomie AA (zalecana rozszerzona zgodność z WCAG 2.2 AA).
b) Panel CMS musi wspierać wymuszanie lub podpowiadanie tekstów alternatywnych, transkrypcji audio/wideo oraz poprawnej hierarchii nagłówków.
c) Przed odbiorem Wykonawca przeprowadzi testy automatyczne i manualne z użyciem czytników ekranu (NVDA, VoiceOver, TalkBack) i przekaże pisemny raport dostępności cyfrowej.

4. Odbiór (UAT), gwarancja (SLA), szkolenie i rozbicie kosztów:
a) Odbiór następuje na podstawie protokołu odbioru końcowego bez zastrzeżeń po pozytywnych testach akceptacyjnych (UAT) i dostarczeniu raportu WCAG.
b) Minimalny okres gwarancji na wdrożony system: 24 miesiące od podpisania protokołu odbioru końcowego, z czasami usunięcia błędów (SLA): błędy krytyczne do [np. 24–48 h], pozostałe do [np. 5 dni roboczych].
c) Zakres obejmuje szkolenie dla [np. 3–5] redaktorów/pracowników oraz instrukcję obsługi CMS.
d) Wycena musi jasno rozdzielać:
   - pozycję 1: koszt jednorazowy zaprojektowania, programowania, testów WCAG, wdrożenia i szkolenia (wraz z podziałem na etapy/moduły do kosztorysu SOP MKiDN),
   - pozycję 2: szacowany roczny koszt hostingu i opcjonalnego utrzymania technicznego po okresie gwarancji.

5. Termin i forma wyceny:
Niniejsze zapytanie służy szacowaniu wartości zamówienia do kosztorysu SOP (nie stanowi oferty w rozumieniu KC i nie zwalnia z właściwej procedury wyboru wykonawcy w realizacji). Prosimy o przesłanie wyceny szacunkowej (netto i brutto, ze wskazaniem statusu VAT) w terminie do [DD.MM.RRRR] na adres [e-mail Zamawiającego].
```

## Orientacyjne widełki rynkowe (2026–2027)

| Zakres / moduł | Orientacyjne widełki | Uwagi techniczne i formalne |
|---|---|---|
| Archiwum cyfrowe zbiorów (kolekcje, wyszukiwarka, metadane, panel CMS, WCAG 2.1 AA) | 28 000 – 75 000 zł | Otwarty kod źródłowy bez licencji zamkniętych; gotowe do wieloletniego publikowania zdigitalizowanych zbiorów. |
| Interaktywna mapa pamięci / oś czasu z nagraniami audio-wideo i transkrypcjami | 20 000 – 50 000 zł | Sprawdzony format do projektów dziedzictwa lokalnego i archiwów społecznych (np. Punkty Porozumienia). |
| Wirtualny spacer 360° po zdigitalizowanych zbiorach lub wystawie (10–25 panoram, WCAG 2.1 AA) | 15 000 – 38 000 zł | W Kulturze Cyfrowej 2027 wyłącznie w ramach udostępniania zdigitalizowanych zasobów (bez finansowania działań edukacyjnych ze środków MKiDN); moduły edukacyjne i interaktywne pasują do Nowych Mediów. |
| Prototyp / pilotaż interaktywnej aplikacji lub doświadczenia AI/XR (program Nowe Media) | 35 000 – 120 000 zł | Obejmuje projekt UX/UI, prototyp interaktywny, oprogramowanie pilotażowe (np. narrator AI, aplikacja web/XR) i testy. |
| Digitalizacja i opracowanie metadanych + udostępnienie online (pakiet startowy 200–1000 obiektów) | 12 000 – 40 000 zł | Koszt uzależniony od rodzaju nośnika (fotografie, dokumenty, taśmy audio, obiekty przestrzenne 3D). |
| Hosting, kopie bezpieczeństwa i opieka techniczna po wdrożeniu (rocznie) | 3 000 – 9 000 zł / rok | Wskazywane oddzielnie od kosztów wytworzenia systemu — zgodnie z zasadą rozdzielenia inwestycji i utrzymania. |

## Oficjalne źródła programu

- [Programy Ministra Kultury i Dziedzictwa Narodowego na 2027 r. — Gov.pl](https://www.gov.pl/web/kultura/programy-2027)
- [Program Kultura Cyfrowa 2027 — specyfikacja i regulamin (Gov.pl)](https://www.gov.pl/web/kultura/kultura-cyfrowa-2027)
- [Program Nowe Media 2027 — specyfikacja i regulamin (Gov.pl)](https://www.gov.pl/web/kultura/nowe-media-2027)
- [System Obsługi Programów MKiDN (SOP) — składanie wniosków](https://sopprogramy.mkidn.gov.pl/site/login)
- [Dostępność cyfrowa (ustawa z 4 kwietnia 2019 r. i WCAG 2.1) — Gov.pl](https://www.gov.pl/web/dostepnosc-cyfrowa)

---
Potrzebujesz bezpłatnej wyceny szacunkowej (rozeznanie rynku) punkt po punkcie do tego OPZ? Prześlij plik lub założenia na **biuro@tech4good.pl** lub przez formularz [tech4good.pl/pl/uslugi/wycena-it-do-dotacji](https://www.tech4good.pl/pl/uslugi/wycena-it-do-dotacji#wycena-opz) (odpowiedź w 24–48 h).
