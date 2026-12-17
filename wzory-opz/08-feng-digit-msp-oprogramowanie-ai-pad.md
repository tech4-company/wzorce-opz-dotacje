# Gotowy wzór OPZ do szacowania wartości oprogramowania i AI — FENG Dig.IT / cyfryzacja MŚP

> **Aktualizacja:** 2026-12-17 | **Pełny poradnik i widełki:** [FENG Dig.IT i cyfryzacja MŚP](https://www.tech4good.pl/pl/poradniki/feng-digit-transformacja-cyfrowa-msp-szacowanie-wartosci-it) | **Licencja:** CC BY 4.0

Wzór pozwala zebrać porównywalne wyceny do wniosku FENG 2.21 Dig.IT (min. 3 oferty nie starsze niż 3 miesiące wg procedury ARP S.A.) lub przygotować zapytanie w Bazie Konkurencyjności (BK2021 >80 000 zł netto) w bezpośrednich naborach regionalnych EFRR dla MŚP. Wyślij go na biuro@tech4good.pl, aby otrzymać wycenę w 24–48 h.

## Wzór OPZ (gotowy do skopiowania)

```text
OPIS PRZEDMIOTU ZAMÓWIENIA (SZACOWANIE WARTOŚCI / ROZEZNANIE RYNKU)
Program: [FENG 2.21 Dig.IT – Transformacja cyfrowa (ARP S.A.) / Program Regionalny – cyfryzacja MŚP]
Zamawiający: [Nazwa przedsiębiorstwa MŚP, branża PKD]

1. Cel biznesowy i zakres prac programistycznych (komponent obligatoryjny):
Zaprojektowanie, zaprogramowanie, integracja i wdrożenie dedykowanego systemu informatycznego wspierającego transformację cyfrową procesów [produkcyjnych / logistycznych / kontroli jakości / obsługi zleceń B2B], obejmującego:
a) analizę przedwdrożeniową procesów i architektury danych oraz opracowanie specyfikacji technicznej i makiet interfejsu,
b) wytworzenie aplikacji webowej dostępnej z komputerów i urządzeń mobilnych (PWA) z modułami: [rejestracja i śledzenie zleceń / planowanie zasobów / pulpity analityczne KPI / obieg dokumentów / portal kontrahenta],
c) [opcjonalnie] wdrożenie modułu sztucznej inteligencji (AI) realizującego [automatyczne odczytywanie i klasyfikację dokumentów / wyszukiwanie w dokumentacji technicznej (RAG) / wsparcie planowania], z zapewnieniem poufności danych przedsiębiorstwa (brak trenowania modeli publicznych na danych Zamawiającego) i zgodności z AI Act (art. 50 — przejrzystość interakcji AI),
d) integrację przez API z istniejącymi narzędziami Zamawiającego ([np. system ERP / księgowy / magazynowy]).

2. Wymagania technologiczne, bezpieczeństwo, RODO i własność intelektualna:
a) Oprogramowanie zostanie zbudowane w otwartych technologiach (open source) bez zamkniętych licencji płatnych za użytkownika (0 zł stałych opłat licencyjnych za silnik systemu) w okresie realizacji i trwałości projektu.
b) Wykonawca przekaże Zamawiającemu kompletny kod źródłowy, dokumentację techniczną i wdrożeniową oraz przeniesie autorskie prawa majątkowe wraz z prawem do wykonywania praw zależnych (bez ograniczeń czasowych i terytorialnych) na polach eksploatacji określonych w umowie, obejmujących co najmniej pola z art. 50 oraz art. 74 ust. 4 ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych — z chwilą odbioru końcowego.
c) System musi spełniać wymagania cyberbezpieczeństwa i RODO: szyfrowanie TLS, uwierzytelnianie wieloskładnikowe (MFA), zarządzanie uprawnieniami (RBAC), rejestr zdarzeń, automatyczne kopie zapasowe na infrastrukturze w EOG oraz umowę powierzenia przetwarzania danych (art. 28 RODO).

3. Standard użyteczności i dostępności cyfrowej (WCAG i Polski Akt o Dostępności):
a) Interfejsy użytkownika (w szczególności portale sprzedażowe, e-commerce, B2B i usługi cyfrowe) muszą spełniać wytyczne WCAG 2.1 na poziomie AA (zalecane WCAG 2.2 AA) oraz — w przypadku małych i średnich przedsiębiorstw objętych ustawą — wymagania Polskiego Aktu o Dostępności (ustawa z dnia 26 kwietnia 2024 r., Dz.U. 2024 poz. 731, obowiązująca od 28 czerwca 2025 r.).
b) Odbiór obejmuje testy funkcjonalne, wydajnościowe, testy akceptacyjne (UAT) oraz testy dostępności (automatyczne i manualne czytnikami ekranu NVDA, VoiceOver, TalkBack) potwierdzone raportem.

4. Odbiór (UAT), gwarancja (SLA), szkolenie zespołu i rozbicie kosztów:
a) Odbiór następuje na podstawie protokołu odbioru końcowego bez zastrzeżeń po pozytywnych testach UAT.
b) Minimalna gwarancja jakości na wdrożony system: 24 miesiące od protokołu odbioru końcowego, z SLA usuwania błędów: błędy krytyczne do [np. 24–48 h], pozostałe do [np. 5 dni roboczych].
c) [Komponent fakultatywny] Przeprowadzenie praktycznych szkoleń dla [np. 12] pracowników Zamawiającego z obsługi nowego systemu i bezpiecznego wykorzystania modułu AI (z uwzględnieniem art. 4 AI Act) wraz z instrukcjami.
d) W wycenie szacunkowej prosimy o osobne wskazanie:
   - Część A (obligatoryjna): koszt prac programistycznych, integracji, testów i wdrożenia (z rozbiciem na moduły i pracochłonność w roboczogodzinach),
   - Część B (fakultatywna): koszt szkoleń zespołu,
   - Część C (poza wdrożeniem): szacunkowy roczny koszt hostingu i opcjonalnego utrzymania technicznego (SLA) po okresie gwarancji.

5. Informacje formalne i brak powiązań:
Zapytanie służy wyłącznie rozeznaniu rynku i szacowaniu wartości zamówienia na potrzeby wniosku o dofinansowanie (nie zwalnia z ponownego rozeznania rynku / wyboru wykonawcy po zawarciu umowy o grant, przy zachowaniu zakazu powiązań osobowych i kapitałowych). Prosimy o przesłanie wyceny netto i brutto (ze wskazaniem statusu VAT) do dnia [DD.MM.RRRR] na adres [e-mail Zamawiającego].
```

## Orientacyjne widełki rynkowe (2026–2027)

| Zakres / moduł | Orientacyjne widełki | Uwagi techniczne i formalne |
|---|---|---|
| Dedykowana aplikacja webowa / system obiegu zleceń, harmonogramowania lub kontroli jakości (MVP → produkcja) | 70 000 – 220 000 zł | Koszt obligatoryjny w Dig.IT (zlecenie prac programistycznych); pełne przekazanie kodu źródłowego i praw. |
| System raportowania produkcji, analityki BI i integracji API (ERP / CRM / arkusze / czujniki) | 55 000 – 160 000 zł | Obejmuje hurtownię/warstwę integracyjną, pulpity zarządcze, role użytkowników i eksport danych. |
| Wdrożenie modułu AI / automatyzacji (OCR dokumentów, asystent bazy wiedzy RAG, predykcja lub klasyfikacja) | 45 000 – 140 000 zł | Wskazuje się konkretny mierzalny proces biznesowy, kontrolę dostępu do danych firmowych i testy jakości. |
| Portal B2B dla klientów i kontrahentów (zamówienia, statusy zleceń, dokumenty, reklamacje, WCAG 2.1 AA) | 60 000 – 150 000 zł | Otwarte technologie bez opłat licencyjnych za użytkownika (per-seat), gotowe do rozbudowy. |
| Szkolenia pracowników z obsługi wdrożonego oprogramowania i narzędzi AI (koszt fakultatywny) | 8 000 – 28 000 zł | W Dig.IT komponent fakultatywny (szkolenia + sprzęt IT) może stanowić łącznie do 40% kosztów kwalifikowalnych. |
| Utrzymanie techniczne, hosting w chmurze UE, monitoring i aktualizacje bezpieczeństwa (rocznie) | 9 000 – 24 000 zł / rok | Wyceniane oddzielnie od prac programistycznych w celu przejrzystego rozliczenia refundacji i trwałości. |

## Oficjalne źródła programu

- [Dig.IT – Transformacja cyfrowa (FENG 2.21) — Agencja Rozwoju Przemysłu S.A.](https://digit.arp.pl)
- [Program Fundusze Europejskie dla Nowoczesnej Gospodarki (FENG) 2021–2027](https://nowoczesnagospodarka.gov.pl)
- [Wytyczne kwalifikowalności 2021–2027 i portal Funduszy Europejskich](https://funduszeeuropejskie.gov.pl)
- [Baza Konkurencyjności (BK2021)](https://bazakonkurencyjnosci.funduszeeuropejskie.gov.pl)

---
Potrzebujesz bezpłatnej wyceny szacunkowej (rozeznanie rynku) punkt po punkcie do tego OPZ? Prześlij plik lub założenia na **biuro@tech4good.pl** lub przez formularz [tech4good.pl/pl/uslugi/wycena-it-do-dotacji](https://www.tech4good.pl/pl/uslugi/wycena-it-do-dotacji#wycena-opz) (odpowiedź w 24–48 h).
