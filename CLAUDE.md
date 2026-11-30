# ID Faktura — aplikacja na iPhone'a i iPada

**Co to jest:** natywna powłoka (Capacitor 8, Swift Package Manager) wokół `https://idfaktura.pl/app/`.
Odpowiednik aplikacji na Androida (`ADRIA\idfaktura-android`, TWA). Zero osobnego kodu aplikacji —
wdrożenie frontendu ID Faktury = aktualizacja u użytkowników bez nowej wersji w App Store.

**Status (2026-11-30):** kompiluje się na symulator (GitHub Actions, macos-15 + Xcode 26.3), NIEOPUBLIKOWANY w App Store. **Repo jest PUBLICZNE** (decyzja ownera 30.11 — prywatne blokowały rozliczenia Actions): nic poufnego tu nie commitować. Identyfikator `pl.idfaktura.app`, wersja 1.0 (1).

## Jak to działa

- `capacitor.config.json` → `server.url` wskazuje produkcję; `allowNavigation` wpuszcza `konto.silers.pl`
  (logowanie SSO odbywa się w tym samym oknie).
- `www/offline.html` — ekran „Brak połączenia” (Styl ID), pokazywany, gdy strona się nie ładuje.
- Do nagłówka przeglądarki dopisywane jest `IDFakturaIOS/1.0` — po tym frontend rozpoznaje aplikację na iOS.
- `ios/` — projekt Xcode wygenerowany przez `npx cap add ios --packagemanager SPM`, trzymany w repo
  (ikona, ekran startowy, `Info.plist` z opisami uprawnień po polsku).

## Budowanie (bez Maca)

GitHub Actions, `.github/workflows/ios.yml`, maszyna macOS:
- każdy push → kompilacja na symulator + zrzut ekranu jako artefakt (bez konta Apple),
- ręcznie „Run workflow” z zaznaczonym `testflight` → podpisane archiwum i wysyłka do TestFlight.

Sekrety repozytorium potrzebne do TestFlight (ustawia owner, nigdy do plików):
`ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` (klucz API App Store Connect, rola App Manager), `APPLE_TEAM_ID`.

Po zmianie `capacitor.config.json` albo wtyczek: `npm install && npx cap sync ios`, commit.

## Twarde reguły

- **Żadnych cen, cennika ani płatności za abonament w aplikacji na iOS** — Apple wymaga wtedy własnego
  systemu płatności (wytyczna 3.1.1). Frontend ukrywa te miejsca po `IDFakturaIOS` w nagłówku przeglądarki.
- Klucze `.p8`, certyfikaty i profile nie trafiają do repo (`.gitignore`).
- Oświadczenia prawne w App Store Connect (umowy, zgodność eksportowa, prywatność) klika owner.
- Recenzent Apple dostaje wejście przez demo (`/app/demo`) — bez prawdziwego konta klienta.

## Otwarte przed wysłaniem do recenzji

- [ ] potwierdzić płatne konto Apple Developer na firmę, sekrety w repo
- [ ] rekord aplikacji w App Store Connect (`pl.idfaktura.app`), karta sklepu, zrzuty 6,9″ i iPad 13″
- [x] frontend: ukrycie cennika/checkoutu na iOS (faktura PR #121, wdrożone 30.11.2026)
- [ ] test na urządzeniu: logowanie SSO, pobieranie i udostępnianie PDF, aparat (skaner, zdjęcia), mikrofon
- [ ] funkcje natywne pod wytyczną 4.2 (udostępnianie PDF przez menu systemowe; powiadomienia — do decyzji)
- [ ] usuwanie konta dostępne z aplikacji (jest `konto.silers.pl/account/delete` — dodać wejście w menu)
