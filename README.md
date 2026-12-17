# Architektura & Wnętrza — koncepcja v2

Wstępny one-page dla pracowni Moniki Kowalewskiej. Projekt w `index.html`, z osobną galerią w `realizacje.html`.

## Potwierdzony kierunek

- Paleta: **Smoky Black** `#11120D`, **Olive Drab** `#565449`, **Bone** `#D8CFBC`, **Floral White** `#FFFBF4`.
- Napisy wyłącznie czarne lub białe, bez kursywy.
- Duży hero **bez nagłówka i opisów**, z ruchomym światłem/cieniami oraz dwoma przyciskami „Zobacz realizacje” i „Skontaktuj się”.
- „O mnie”: jeden duży ozdobny nagłówek (Montserrat / geometryczny styl AZURITE), tekst autorki i jej portret.
- Pełnoszeroki fotograficzny przerywnik z cytatem i animacją światła.
- Karuzela realizacji: 12 okładek aktualnych realizacji, płynna pętla, pauza po najechaniu, przeciąganie; kafle prowadzą do galerii na `realizacje.html`.
- Menu: tylko „Realizacje” (podstrona) i „Kontakt”. Logo pracowni odtworzone jako SVG.
- Oferta przebudowana na materiałową fotografię i prostą numerowaną listę usług — bez kafelków.
- Sekcja procesu: wizualny przerywnik + cztery kroki.
- Opinie: trzy karty na spokojnym, czystym tle.
- Kontakt: formularz, następnie odrębna sekcja „Bądź na bieżąco” z dużą fotografią, Instagramem i Facebookiem.

## Grafiki koncepcyjne

Kod używa obrazów poglądowych jako **awaryjnych tłach**. Po dodaniu tych plików do katalogu `assets/` loader automatycznie je włączy:

```
assets/hero.webp
assets/quote.webp
assets/process.webp
assets/offer.webp
assets/social.webp
```

Wygenerowane grafiki dostarczono osobno w archiwum `architekturawnetrza_grafiki_koncepcyjne.zip`, zawierającym te 5 plików. Fotografie są **koncepcyjne, a nie realizacjami klientki**.

## Do uzupełnienia

- Oryginalny plik logo zamiast podpisu A&W.
- ~~Fotografie realizacji~~ — dodane (12 projektów, 188 zdjęć, `realizacje.html` + karuzela).
- Potwierdzić dwa robocze tytuły oraz treści z pracownią.
- Docelowa obsługa wysyłania formularza: obecnie jest `mailto:` otwierające program pocztowy.
- Przed produkcją sprawdzić dane kontaktowe, treści i opinie oraz usunąć `noindex,nofollow`.

## Podgląd

GitHub Pages: https://jakubskrzypiec.github.io/architekturawnetrza/

Projekt responsywny, z obsługą `prefers-reduced-motion`.
