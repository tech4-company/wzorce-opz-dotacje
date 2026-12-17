# Gotowy wzór OPZ — szkolenia AI i wdrożenie narzędzia AI (EOG FSO, FERS, RPO, NIW)

> **Aktualizacja:** 2026-12-17 | **Pełny poradnik i widełki:** [Szkolenia i wdrożenia AI w dotacjach](https://www.tech4good.pl/pl/poradniki/szkolenia-ai-i-wdrozenia-ai-w-dotacjach-ngo-jst-wycena) | **Licencja:** CC BY 4.0

Szablon obejmuje zarówno część szkoleniową, jak i wdrożenie bezpiecznego narzędzia AI (asystenta RAG lub aplikacji edukacyjnej) zgodnego z RODO i WCAG. Wyślij go na biuro@tech4good.pl, aby uzyskać wycenę w 24–48 h.

## Wzór OPZ (gotowy do skopiowania)

```text
OPIS PRZEDMIOTU ZAMÓWIENIA (ROZEZNANIE RYNKU / SZACOWANIE WARTOŚCI)
Projekt planowany w ramach: [Fundusz Społeczeństwa Obywatelskiego EOG / FERS / Program Regionalny / NIW PROO lub NOWEFIO]
Zamawiający: [Nazwa organizacji pozarządowej / JST / instytucji edukacyjnej lub kultury]

1. Zakres zamówienia:
Realizacja pakietu podnoszenia kompetencji i wdrożenia sztucznej inteligencji obejmującego:
Część I — Szkolenia praktyczne z AI (zgodne z art. 4 AI Act):
a) przeprowadzenie [np. 2] praktycznych warsztatów (łącznie [np. 12] godzin dydaktycznych) w formie [online / stacjonarnej lub hybrydowej] dla [np. 15] uczestników (pracowników/wolontariuszy/kadry),
b) program obejmujący realne zastosowania w organizacji (opracowanie dokumentów, analiza danych, komunikacja, wsparcie dostępności i prostego języka), zasady bezpieczeństwa informacji, RODO oraz wymogi rozporządzenia AI Act (art. 4 — kompetencje AI, art. 50 — obowiązki przejrzystości),
c) przekazanie materiałów szkoleniowych (PDF dostępny cyfrowo), projektu wewnętrznej polityki korzystania z AI oraz pełnej dokumentacji rozliczeniowej na potrzeby grantodawcy: szczegółowy program z liczbą godzin dydaktycznych, listy obecności, ankiety ewaluacyjne pre/post oraz imienne zaświadczenia ukończenia.

Część II — [Opcjonalnie] Wdrożenie dedykowanego narzędzia AI:
a) zaprojektowanie, zaprogramowanie i wdrożenie webowej aplikacji AI ([asystent bazy wiedzy RAG / interaktywny narrator edukacyjny / narzędzie wspierające zespół]) działającej w przeglądarce (RWD/PWA),
b) zdefiniowanie ścisłego zakresu wiedzy (źródła zatwierdzone przez Zamawiającego), granic odpowiedzi, mechanizmów moderacji treści oraz jawnego oznaczenia interakcji z AI (zgodnie z art. 50 AI Act, obowiązującym od 2.08.2026 r.),
c) wdrożenie mechanizmu twardych limitów budżetowych dla wywołań komercyjnego API modeli językowych oraz panelu administracyjnego do aktualizacji bazy wiedzy.

2. Wymagania technologiczne, RODO i prawa autorskie:
a) Warstwa aplikacyjna (kod źródłowy) zostanie zbudowana w otwartych technologiach (open source) bez płatnych licencji zamkniętych za oprogramowanie; koszty zewnętrznego API modeli językowych (tokeny LLM) stanowią odrębny koszt eksploatacyjny kontrolowany twardym limitem miesięcznym.
b) Wykonawca przekaże Zamawiającemu kompletny kod źródłowy, dokumentację techniczną oraz przeniesie autorskie prawa majątkowe wraz z prawem do wykonywania praw zależnych do wytworzonego oprogramowania i materiałów szkoleniowych na polach eksploatacji określonych w umowie, obejmujących co najmniej pola z art. 50 oraz art. 74 ust. 4 ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych.
c) Rozwiązanie musi zapewniać przetwarzanie danych zgodnie z RODO (bez trenowania publicznych modeli na danych wprowadzanych przez Zamawiającego, minimalizacja danych osobowych, szyfrowanie transmisji, umowa powierzenia przetwarzania danych z art. 28 RODO przy przetwarzaniu danych osobowych).

3. Dostępność cyfrowa (WCAG 2.1 AA):
a) Interfejs aplikacji AI oraz cyfrowe materiały szkoleniowe muszą spełniać wymogi ustawy z dnia 4 kwietnia 2019 r. o dostępności cyfrowej (a dla NGO wymogi regulaminu naboru i art. 4 ust. 3 ustawy z 19 lipca 2019 r.) oraz standardu WCAG 2.1 na poziomie AA (zalecana rozszerzona zgodność z WCAG 2.2 AA).
b) Przed odbiorem aplikacji Wykonawca przeprowadzi testy automatyczne i manualne czytnikami ekranu (NVDA, VoiceOver, TalkBack) oraz przekaże raport dostępności.

4. Odbiór (UAT), gwarancja (SLA) i struktura wyceny:
a) Odbiór Części II następuje na podstawie protokołu odbioru końcowego po testach akceptacyjnych (UAT) i dostarczeniu raportu WCAG; wymagana jest minimum 24-miesięczna gwarancja na oprogramowanie (SLA: błędy krytyczne do [np. 24–48 h], pozostałe do [np. 5 dni roboczych]).
b) W wycenie należy wyraźnie rozdzielić:
   - koszt szkoleń, dokumentacji rozliczeniowej i materiałów (stawka za godzinę/dzień szkoleniowy i łącznie),
   - jednorazowy koszt zaprojektowania, budowy, testów WCAG i wdrożenia aplikacji AI,
   - szacunkowy roczny koszt utrzymania technicznego, hostingu i limitu zapytań API po wdrożeniu.

5. Informacja o rozeznaniu rynku:
Zapytanie ma charakter wyłącznie szacunkowy na potrzeby przygotowania budżetu wniosku o dofinansowanie (nie zwalnia z właściwej procedury wyboru wykonawcy w realizacji). Prosimy o podanie cen netto i brutto (wraz ze statusem VAT, w tym ewentualnym zwolnieniem przedmiotowym szkoleń zawodowych z art. 43 ust. 1 pkt 29 lit. c ustawy o VAT) do dnia [DD.MM.RRRR] na adres [e-mail Zamawiającego].
```

## Orientacyjne widełki rynkowe (2026–2027)

| Zakres / moduł | Orientacyjne widełki | Uwagi techniczne i formalne |
|---|---|---|
| Praktyczny warsztat / szkolenie z AI dla zespołu NGO lub JST (1 dzień / 6–8 h, grupa 8–16 osób, materiały i polityka AI) | 3 500 – 8 500 zł | Obejmuje przygotowanie pod realne procesy organizacji, zasady RODO/AI Act, gotowe procedury i wzory promptów. |
| Cykl szkoleniowo-mentoringowy z AI i dostępności cyfrowej (3–5 spotkań + konsultacje wdrożeniowe) | 9 000 – 22 000 zł | Sprawdza się w projektach budowania potencjału (EOG FSO, PROO, NOWEFIO, FERS) oraz programach edukacyjnych. |
| Wdrożenie dedykowanego asystenta AI / bazy wiedzy (RAG) dla zespołu lub mieszkańców (web/PWA, WCAG 2.1 AA) | 22 000 – 65 000 zł | Asystent odpowiada wyłącznie na podstawie zweryfikowanych dokumentów organizacji, z pełną kontrolą granic i cytowaniem źródeł. |
| Interaktywny narrator AI / narzędzie edukacyjne na wystawę, spektakl lub warsztaty młodzieżowe | 18 000 – 55 000 zł | Zaprojektowana persona, filtry bezpieczeństwa treści dla dzieci i młodzieży, panel prowadzącego (jak w realizacji AI-Bajka). |
| Platforma e-learningowa (LMS) z kursami o AI / kompetencjach cyfrowych, quizami i certyfikatami | 25 000 – 70 000 zł | Otwarte technologie bez opłat za każdego kursanta, raportowanie wskaźników dla grantodawcy, WCAG 2.1 AA. |
| Utrzymanie techniczne, hosting w UE i monitoring jakości / limitów API modeli (rocznie) | 3 600 – 12 000 zł / rok | Koszty zużycia tokenów API zawsze szacuje się oddzielnie (z twardym limitem miesięcznym), by uniknąć niespodziewanych rachunków. |

## Oficjalne źródła programu

- [Fundusz Społeczeństwa Obywatelskiego EOG 2021–2028 — oficjalny portal programu (fso.org.pl)](https://eeagrants.org/pl/eea-civil-society-fund-poland)
- [Program Fundusze Europejskie dla Rozwoju Społecznego (FERS) 2021–2027](https://rozwojspoleczny.gov.pl)
- [Narodowy Instytut Wolności – Centrum Rozwoju Społeczeństwa Obywatelskiego (PROO, NOWEFIO)](https://niw.gov.pl)
- [Dostępność cyfrowa (ustawa z 4 kwietnia 2019 r. i WCAG 2.1) — Gov.pl](https://www.gov.pl/web/dostepnosc-cyfrowa)

---
Potrzebujesz bezpłatnej wyceny szacunkowej (rozeznanie rynku) punkt po punkcie do tego OPZ? Prześlij plik lub założenia na **biuro@tech4good.pl** lub przez formularz [tech4good.pl/pl/uslugi/wycena-it-do-dotacji](https://www.tech4good.pl/pl/uslugi/wycena-it-do-dotacji#wycena-opz) (odpowiedź w 24–48 h).
