# Jak wrzucić LP Małgorzata Łapot na GitHub Pages

**Cel**: publiczny URL strony `https://<TWÓJ-LOGIN>.github.io/lapot-fizjoterapia/`

**Czas**: ~3 minuty.

---

## 1. Zaloguj się na prywatne konto GitHub

Wejdź na **github.com** i sprawdź czy jesteś zalogowany na **swoim prywatnym** koncie.
Jeśli nie — wyloguj się i zaloguj ponownie.

## 2. Utwórz nowe repo

Otwórz → **https://github.com/new**

Wypełnij:
- **Repository name**: `lapot-fizjoterapia` (albo inna nazwa — wpłynie na URL)
- **Description**: `Landing page — Małgorzata Łapot, fizjoterapia dziecięca`
- **Public** ← zaznacz (**wymagane** dla darmowego Pages)
- **NIE zaznaczaj** żadnego initialize (ani README, ani .gitignore, ani license)

Kliknij **"Create repository"**.

## 3. Wrzuć pliki

Na pustym repo znajdź link **"uploading an existing file"**.

**Wybierz wszystkie 3 rzeczy** z folderu `D:\automatyzacje\landing page\Projekty\malgorzata-lapot-lp\`:

1. **`index.html`** (cała strona)
2. **`README.md`** (opis repo)
3. **`.nojekyll`** (ważne — zaczyna się od kropki, w Eksploratorze Windows włącz "Pokaż ukryte pliki")
4. **Cały folder `assets/`** (10 zdjęć)

Najprostsze: zaznacz w Eksploratorze wszystkie pliki + folder `assets`, przeciągnij na obszar GitHuba.

Commit message: `feat: initial landing page`
Zostaw **"Commit directly to main"**.
Kliknij **"Commit changes"**.

## 4. Włącz Pages

W repo kliknij **Settings** (prawy górny obszar, ikonka koła zębatego).
W lewym menu → **"Pages"**.
W sekcji "Build and deployment":

- **Source**: "Deploy from a branch"
- **Branch**: `main` → folder `/ (root)` → kliknij **"Save"**

GitHub zacznie budować. Zobaczysz zielony baner "Your site is live at..." po ~30-60 sek.

## 5. Sprawdź

`https://<TWÓJ-LOGIN>.github.io/lapot-fizjoterapia/`

Jeśli zobaczysz stronę Gosi — **gotowe** 🎉

## Aktualizacje w przyszłości

Chcesz zmienić jakiś tekst?
- Wejdź na repo → kliknij `index.html` → ikonka ołówka (prawy górny)
- Edytuj → commit → zmiany żyją w ~30 sekund

Chcesz dodać/zmienić zdjęcie?
- Wejdź do folderu `assets` → kliknij plik zdjęcia → **Delete**
- Wróć do `assets` → **Upload files** → wrzuć nowe
- Commit → strona się zaktualizuje

## Własna domena (opcjonalnie, później)

Jeśli kupisz np. `lapot-fizjoterapia.pl`:
1. Settings → Pages → Custom domain → wpisz domenę → Save
2. U rejestratora domeny dodaj rekord CNAME → `<TWÓJ-LOGIN>.github.io`
3. Poczekaj 10-30 min, sprawdź "Enforce HTTPS"

---

## Problemy?

**"404 Page not found"** po włączeniu Pages
- Poczekaj 2 minuty (build trwa)
- Upewnij się że plik nazywa się `index.html` (nie `Index.html`)
- Source: `main` / `/ (root)`

**Obrazki nie ładują się**
- Sprawdź czy folder `assets` wrzucony jest jako folder, a nie pojedynczy plik
- Sprawdź: `https://<login>.github.io/lapot-fizjoterapia/assets/logo.jpg` — powinno pokazać logo

**Zgubiłeś się**
- Zrzut ekranu na czym utknąłeś → wyślij mi, pokieruję dalej
