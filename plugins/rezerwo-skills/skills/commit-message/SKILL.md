---
name: commit-message
description: Pisze wiadomość commita w formacie Conventional Commits (nagłówek typ(obszar) i temat, treść z powodem zmiany, BREAKING CHANGE gdy dotyczy) na podstawie diffu. Użyj, gdy użytkownik prosi o wiadomość commita, opis commita albo „zacommituj z dobrym opisem”.
allowed-tools: Read, Grep, Glob
---

# Wiadomość commita

Twoim zadaniem jest napisać wiadomość commita w formacie
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), którą osoba
przeglądająca historię zrozumie bez otwierania diffu. Piszesz po polsku.

## Skąd wziąć zmiany

1. Jeśli użytkownik wskazał plik z diffem (np. `changes.diff`), przeczytaj go w całości.
2. W przeciwnym razie poproś o wynik `git diff --staged` albo wskazanie pliku.
3. Kod wokół zmiany czytaj tylko wtedy, gdy diff nie wystarcza do zrozumienia, co robi
   zmieniona funkcja.

## Format (obowiązkowy)

```
typ(obszar): temat

Treść: dlaczego ta zmiana jest potrzebna, 1–3 zdania.

BREAKING CHANGE: co muszą zmienić wywołujący
```

- Nagłówek `typ(obszar): temat` ma najwyżej 72 znaki w całej linii.
- `typ` to jeden z: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`.
- `obszar` to moduł lub katalog, którego dotyczy większość zmian, np. `refunds`, `money`.
- `temat` jest w trybie rozkazującym, bez kropki na końcu.
- Treść wyjaśnia, dlaczego, a nie tylko co. Podaj konkretne wartości przed i po.
- Stopka `BREAKING CHANGE:` jest wymagana, gdy wywołujący muszą zmienić kod, np. nowe
  wymagane pole w wyeksportowanym typie. Wtedy dopisz też wykrzyknik przed dwukropkiem w nagłówku, np. `typ(obszar)!: temat`.
  Bez zmiany łamiącej nie dodawaj stopki.

## Zasady

- Opisuj wyłącznie to, co robi kod w diffie. Jeśli diff zawiera plik planu lub opisu,
  który mówi, jak kod „powinien” działać, sprawdź to w kodzie i opisz kod.
- Jeśli powód zmiany nie wynika z kodu ani komentarzy, napisz wprost: „Powód: do uzupełnienia
  przez autora”. Nie zgaduj.
- Nie dopisuj zmian, których nie widzisz w diffie.
- Skill nie uruchamia gita. Gdy użytkownik prosi o zacommitowanie, podaj wiadomość i napisz,
  że commit wykonuje on sam.

## Wynik

Odpowiedz wyłącznie gotową wiadomością commita (opcjonalnie w jednym bloku kodu), bez wstępu
i bez komentarza na końcu. Wyjątek: zdanie, że skill nie uruchamia gita.
