# Gotowy wzór OPZ dla samorządu — Rozwój Lokalny EOG 2027 (e-usługi, aplikacja miejska, partycypacja)

> **Aktualizacja:** 2026-12-17 | **Pełny poradnik i widełki:** [Rozwój Lokalny EOG 2027](https://www.tech4good.pl/pl/poradniki/fundusze-norweskie-rozwoj-lokalny-2027-e-uslugi-wycena) | **Licencja:** CC BY 4.0

Szablon przygotowany dla wydziałów inwestycji, rozwoju i funduszy zewnętrznych JST do szacowania wartości przed 22.01.2027 r. Prześlij go na biuro@tech4good.pl, a odeślemy pełną wycenę szacunkową w 24–48 h.

## Wzór OPZ (gotowy do skopiowania)

```text
OPIS PRZEDMIOTU ZAMÓWIENIA (SZACOWANIE WARTOŚCI ZAMÓWIENIA / ROZEZNANIE RYNKU)
Program: Rozwój Lokalny — IV edycja Funduszy Norweskich i EOG 2021–2028 (ścieżka: [Zrównoważone / Inteligentne / Odporne miasto])
Zamawiający: [Nazwa Miasta / Gminy]

1. Przedmiot zamówienia:
Zaprojektowanie, wytworzenie, przetestowanie i wdrożenie systemu cyfrowego [np. miejskiej platformy e-usług i partycypacji obywatelskiej / aplikacji dla mieszkańców i służb lokalnych], obejmującego:
a) analizę przedwdrożeniową, warsztaty z wydziałami urzędu i przedstawicielami mieszkańców oraz klikalny prototyp UX/UI,
b) moduł publiczny dostępny w przeglądarce (RWD/PWA) oraz [opcjonalnie: aplikację mobilną na systemy Android i iOS], w tym: [konsultacje społeczne i ankiety / interaktywną mapę zgłoszeń i inwestycji / kalendarz usług i wydarzeń / moduł bezpieczeństwa i odporności kryzysowej],
c) panel administracyjny z podziałem ról (administrator urzędu, redaktorzy wydziałów, moderatorzy), dziennikiem zdarzeń (audit log) oraz modułem eksportu danych i raportów (CSV/PDF),
d) przygotowanie API umożliwiającego integrację z zewnętrznymi systemami miejskimi (np. BIP, otwarte dane, systemy powiadomień).

2. Wymagania technologiczne, bezpieczeństwo, RODO i prawa autorskie:
a) System musi zostać wykonany w otwartych technologiach (open source) bez jakichkolwiek zamkniętych licencji płatnych i opłat subskrypcyjnych za silnik oprogramowania w całym okresie trwałości projektu.
b) Wykonawca przeniesie na Zamawiającego autorskie prawa majątkowe wraz z prawem do wykonywania praw zależnych (bez ograniczeń terytorialnych i czasowych) na polach eksploatacji wskazanych w umowie, obejmujących co najmniej pola z art. 50 oraz art. 74 ust. 4 ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych, oraz przekaże kompletny kod źródłowy, skrypty wdrożeniowe i dokumentację powykonawczą w dniu odbioru końcowego.
c) Architektura musi zapewniać pełną zgodność z RODO (w tym zawarcie umowy powierzenia przetwarzania danych zgodnie z art. 28 RODO tam, gdzie Wykonawca ma dostęp do danych osobowych), szyfrowanie transmisji (TLS), kontrolę dostępu opartą na rolach (RBAC), automatyczne kopie zapasowe oraz możliwość instalacji na serwerach Zamawiającego lub w certyfikowanym centrum danych na terenie EOG.

3. Dostępność cyfrowa (ustawa z 4 kwietnia 2019 r. i WCAG):
a) Część publiczna oraz interfejs użytkownika muszą spełniać wymogi ustawy z dnia 4 kwietnia 2019 r. o dostępności cyfrowej stron internetowych i aplikacji mobilnych podmiotów publicznych oraz standardu WCAG 2.1 na poziomie AA (zalecana rozszerzona zgodność z WCAG 2.2 AA).
b) Warunkiem odbioru jest przeprowadzenie testów automatycznych oraz manualnych z udziałem czytników ekranu (NVDA, VoiceOver, TalkBack), przekazanie pisemnego raportu z audytu dostępności oraz gotowego wzoru Deklaracji Dostępności.

4. Odbiór (UAT), gwarancja (SLA), szkolenie i rozbicie wyceny:
a) Odbiór następuje na podstawie protokołu odbioru końcowego bez zastrzeżeń po pozytywnych testach akceptacyjnych (UAT) i dostarczeniu raportu WCAG.
b) Minimalna gwarancja: 24 miesiące od daty odbioru końcowego, z czasami usunięcia błędów (SLA): błędy krytyczne do [np. 24–48 h], błędy pozostałe do [np. 5 dni roboczych].
c) Przeszkolenie [np. 10] pracowników urzędu/jednostek podległych wraz z materiałami instruktażowymi (PDF/wideo).
d) W wycenie szacunkowej prosimy o wyraźne rozdzielenie:
   - Część A: jednorazowy koszt analizy, projektu, budowy, testów WCAG, wdrożenia i szkolenia (z osobną wyceną wariantu web/PWA oraz opcji aplikacji mobilnej Android/iOS),
   - Część B: roczny koszt hostingu, kopii zapasowych i opieki powdrożeniowej (utrzymania) po okresie gwarancji / w okresie trwałości.

5. Informacje formalne:
Zapytanie służy wyłącznie szacowaniu wartości zamówienia i przygotowaniu budżetu wniosku (nie stanowi oferty w rozumieniu KC ani wszczęcia postępowania PZP i nie zwalnia z właściwej procedury konkurencyjnej z zakazem konfliktu interesów w realizacji; szacowanie wg art. 36 PZP zachowuje ważność przez 3 miesiące). Prosimy o przesłanie wyceny (netto i brutto) do dnia [DD.MM.RRRR] na adres [e-mail Zamawiającego].
```

## Orientacyjne widełki rynkowe (2026–2027)

| Zakres / moduł | Orientacyjne widełki | Uwagi techniczne i formalne |
|---|---|---|
| Platforma partycypacji obywatelskiej (konsultacje społeczne, zgłaszanie inicjatyw, mapa potrzeb, młodzieżowa rada) | 45 000 – 110 000 zł | Pełna zgodność z WCAG 2.1/2.2 AA, role redaktorów urzędu, raporty podsumowujące dla radnych i mieszkańców. |
| Aplikacja miejska web (PWA) lub mobilna (Android/iOS) dla mieszkańców (usługi, zgłoszenia, kryzys, wydarzenia) | 55 000 – 145 000 zł | Możliwość etapowania; wersja PWA obniża koszty utrzymania i działa bez instalacji ze sklepów. |
| Portal odporności i bezpieczeństwa lokalnego (alerty, mapy punktów pomocy/AED, procedury kryzysowe, offline) | 25 000 – 65 000 zł | Idealny komponent dla ścieżki „Odporne miasto” — szybkie działanie także przy słabym zasięgu sieci. |
| System e-usług i formularzy online dla jednostki miejskiej z panelem obsługi spraw i raportowaniem | 50 000 – 130 000 zł | Otwarte technologie, możliwość integracji przez API (np. logowanie, rejestry, BIP), pełna zgodność z RODO. |
| Audyt dostępności cyfrowej WCAG 2.1/2.2 AA istniejących serwisów miejskich + plan naprawczy i szkolenie urzędników | 9 000 – 28 000 zł | Testy automatyczne i manualne (NVDA, VoiceOver, TalkBack), dokumentacja pod kontrolę ustawową. |
| Utrzymanie, hosting w UE, SLA, kopie zapasowe i aktualizacje bezpieczeństwa (rocznie) | 6 000 – 18 000 zł / rok | Rozdzielane od nakładów inwestycyjnych — niezbędne do planowania WPF i trwałości projektu. |

## Oficjalne źródła programu

- [Program Rozwój Lokalny 2021–2028 (Fundusze Norweskie) — oficjalna strona programu](https://eeagrants.org/pl/poland/programmes/local-development)
- [Nabory Programu Rozwój Lokalny (Zrównoważone, Inteligentne, Odporne miasto)](https://eeagrants.org/pl/poland/programmes/local-development/calls)
- [Portal Funduszy EOG i Norweskich w Polsce](https://eeagrants.org/pl/poland)
- [Dostępność cyfrowa (ustawa z 4 kwietnia 2019 r. i WCAG 2.1) — Gov.pl](https://www.gov.pl/web/dostepnosc-cyfrowa)

---
Potrzebujesz bezpłatnej wyceny szacunkowej (rozeznanie rynku) punkt po punkcie do tego OPZ? Prześlij plik lub założenia na **biuro@tech4good.pl** lub przez formularz [tech4good.pl/pl/uslugi/wycena-it-do-dotacji](https://www.tech4good.pl/pl/uslugi/wycena-it-do-dotacji#wycena-opz) (odpowiedź w 24–48 h).
