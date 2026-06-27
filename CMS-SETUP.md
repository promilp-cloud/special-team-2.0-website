# Decap CMS Setup — Special Team 2.0

Lekki, darmowy, Git-based CMS dla Twojej statycznej strony.

## Co zostało dodane

- `admin/index.html` — panel Decap CMS
- `admin/config.yml` — pełna konfiguracja pól edytowalnych (teksty + obrazy)
- `content/home.json` — ustrukturyzowane dane treści (wszystkie edytowalne sekcje)
- `index.html` zaktualizowany o:
  - atrybuty `data-cms="..."` na kluczowych elementach
  - skrypt hydratacji (`setupCMSHydration`) — ładuje `content/home.json` i aktualizuje stronę
  - przycisk "✎ Edit with CMS" w prawym dolnym rogu (możesz go usunąć)

## Jak uruchomić CMS

### Najłatwiejsza droga: Netlify (zalecane)

1. **Wrzuć folder na GitHub** (lub GitLab/Bitbucket)
   - Stwórz repo (np. `special-team-2.0`)
   - Wrzuć cały folder `special-team-2.0-website` (lub przenieś pliki do roota repo)

2. **Połącz z Netlify**
   - Wejdź na https://app.netlify.com
   - "Add new site" → "Import an existing project"
   - Połącz konto GitHub i wybierz repo
   - Build settings:
     - Build command: (pozostaw puste — to czysta strona statyczna)
     - Publish directory: `.` (lub `special-team-2.0-website` jeśli foldery są w subfolderze)
   - Deploy site

3. **Włącz Decap CMS (Git Gateway + Identity)**
   - W panelu Netlify otwórz swoją stronę
   - Idź do **Site configuration → Identity**
     - Enable Identity
   - W **Identity → Registration** ustaw "Invite only" lub "Open"
   - Idź do **Site configuration → Access control → Git Gateway**
     - Enable Git Gateway

4. **Dodaj pierwszego użytkownika**
   - W Netlify Identity dodaj siebie (Invite users)

5. **Otwórz panel**
   - Twoja strona + `/admin`  np. `https://twoja-nazwa.netlify.app/admin`
   - Zaloguj się przez Netlify Identity
   - Powinieneś zobaczyć "Homepage Content" i móc edytować wszystkie pola + wrzucać nowe zdjęcia

### GitHub Pages (trochę więcej roboty)

1. Wrzuć repo na GitHub.
2. Włącz GitHub Pages (Settings → Pages → Deploy from branch `main` / root).
3. Zmień w `admin/config.yml`:

```yaml
backend:
  name: github
  repo: TWOJ-LOGIN/nazwa-repozytorium
  branch: main
```

4. Musisz stworzyć OAuth App w GitHub (Settings → Developer settings → OAuth Apps) i podać dane w Decap (lub użyć proxy).

**Zalecam zacząć od Netlify** — działa w 5 minut.

## Jak edytować treści

1. Wejdź na `/admin`
2. Wybierz **Homepage Content** → **Homepage**
3. Edytuj dowolne pole (tekst lub obraz)
4. Kliknij **Publish** (zapisuje bezpośrednio do repo)
5. Odśwież stronę główną — zmiany powinny być widoczne od razu (Netlify deployuje automatycznie)

## Ważne wskazówki

- **Obrazy**: Wrzucane pliki lądują w `images/media/`. Możesz później przenieść je ręcznie do `images/` jeśli wolisz.
- **Hydratacja**: Skrypt JS w `index.html` nadpisuje treści z `content/home.json`. Statyczna wersja pozostaje jako fallback.
- **Zaawansowane zmiany** (np. nowe sekcje): Edytuj też `admin/config.yml` + `content/home.json` + dodaj atrybuty w HTML.
- **Formularz kontaktowy**: Wciąż działa na `alert()`. W Netlify możesz włączyć **Forms** (dodaj `netlify` attribute do `<form>`).

## Struktura plików

```
special-team-2.0-website/
├── admin/
│   ├── config.yml
│   └── index.html
├── content/
│   └── home.json
├── images/
│   ├── ...
│   └── media/          ← tu lądują nowe zdjęcia z CMS
├── index.html
└── CMS-SETUP.md
```

## Alternatywy (jeśli kiedyś zechcesz coś jeszcze lżejszego)

- **CushyCMS** — dodajesz klasy `cushycms` i edytujesz przez ich panel (łatwe, ale nie w pełni darmowe na dłuższą metę)
- **TinaCMS** — nowocześniejsze, inline editing (trochę więcej konfiguracji)
- Publii (aplikacja desktopowa)

Decap CMS jest obecnie najlepszym darmowym rozwiązaniem opartym o Git dla statycznych stron.

Powodzenia! Jeśli potrzebujesz pomocy przy konfiguracji Netlify lub zmianie backendu — daj znać.