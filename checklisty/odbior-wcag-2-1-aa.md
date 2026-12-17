# Checklista odbioru dostępności cyfrowej (WCAG 2.1 / 2.2 AA i BIP)

Krótka lista weryfikacyjna dla zamawiających (JST, domy kultury, muzea, biblioteki, szkoły, NGO, MŚP) do zastosowania przed podpisaniem protokołu odbioru końcowego strony WWW, Biuletynu Informacji Publicznej (BIP), aplikacji webowej/mobilnej lub wirtualnego spaceru 360°.

## Podstawy prawne (stan na 2026–2027)

- **Podmioty publiczne:** ustawa z dnia 4 kwietnia 2019 r. o dostępności cyfrowej stron internetowych i aplikacji mobilnych podmiotów publicznych (**WCAG 2.1 AA**; coroczny przegląd i aktualizacja Deklaracji Dostępności do **31 marca**, art. 11; kary administracyjne z art. 19 do 10 000 zł za uporczywy brak dostępności i do 5 000 zł za brak/błędy Deklaracji).
- **Biuletyn Informacji Publicznej (BIP):** ustawa z 6 września 2001 r. o dostępie do informacji publicznej + rozporządzenie MSWiA z 18 stycznia 2007 r. (menu przedmiotowe, metryczka każdej informacji, publiczny rejestr zmian, archiwum wersji).
- **NGO w projektach dotacyjnych:** art. 4 ust. 3 ustawy z 19 lipca 2019 r. o zapewnianiu dostępności osobom ze szczególnymi potrzebami oraz Standardy dostępności dla polityki spójności 2021–2027.
- **Sektor prywatny (MŚP bez mikroprzedsiębiorstw):** Polski Akt o Dostępności — ustawa z 26 kwietnia 2024 r. (Dz.U. 2024 poz. 731, obowiązująca od **28 czerwca 2025 r.**, wdrożenie EAA) obejmująca m.in. e-commerce i usługi cyfrowe dla konsumentów.

## 10 obowiązkowych punktów odbioru przed podpisaniem protokołu

1. **Nawigacja samą klawiaturą (`Tab`, `Shift+Tab`, `Enter`, `Esc`):** każdy link, przycisk, modal, formularz i filtr da się obsłużyć bez myszy, bez pułapek klawiatury, z wyraźnie widocznym fokusem.
2. **Testy z realnymi czytnikami ekranu:** raport obejmuje testy manualne w **NVDA** (Windows), **VoiceOver** (macOS/iOS) oraz **TalkBack** (Android) — same skanery automatyczne wykrywają jedynie ~25–35% kryteriów.
3. **Brak protez typu „nakładka dostępności”:** dostępność jest wbudowana w semantyczny kod HTML/ARIA (poprawne `<h1>–<h6>`, `<nav>`, `<main>`, `<button>`, etykiety `<label>`).
4. **Kontrast i powiększenie:** kontrast tekstu minimum 4.5:1 (3:1 dla dużego tekstu i elementów UI), brak rozpadania się układu przy powiększeniu przeglądarki do **200%** i na ekranie smartfona (320 px).
5. **Multimedia, spacery 360° i mapy:** każde nagranie ma napisy rozszerzone lub transkrypcję; spacer 360° i modele 3D mają równoważną, w pełni dostępną tekstową ścieżkę zwiedzania z opisami alternatywnymi.
6. **Formularze i komunikaty błędów:** błędy walidacji są komunikowane tekstem i programowo powiązane z polem (`aria-describedby` / `aria-invalid`), a dynamiczne odpowiedzi (np. czat AI) korzystają z `aria-live`.
7. **Dokumenty PDF:** publikowane załączniki mają warstwę tekstową (nie skany graficzne), strukturę nagłówków (tagi PDF) i teksty alternatywne dla wykresów.
8. **Panel CMS wspierający redaktorów:** wymusza lub podpowiada dodanie opisu alternatywnego (`alt`) oraz poprawnych nagłówków przy publikacji nowych treści.
9. **Deklaracja Dostępności:** przygotowana zgodnie z oficjalnym wzorem ministerialnym (ze wskazaniem danych kontaktowych i 7-dniowej procedury żądania dostępności).
10. **Kod źródłowy i brak licencji zamkniętych:** przekazanie repozytorium, praw autorskich (art. 50 i art. 74 ust. 4 PrAut), instrukcji użytkownika oraz 24-miesięcznej gwarancji.

---
Więcej o audytach i dostosowaniu: [tech4good.pl/pl/uslugi/audyt-wcag](https://www.tech4good.pl/pl/uslugi/audyt-wcag) · [tech4good.pl/pl/uslugi/strony-www-bip-wcag](https://www.tech4good.pl/pl/uslugi/strony-www-bip-wcag)
