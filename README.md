# Neptune Status

Panel statusu druku dla **Elegoo Neptune 4 Plus** (Klipper + Moonraker). Wersja 2.0: jasny motyw „mata do cięcia”, grafiki tematyczne SVG (szpula, dysza, stół, łódka-Benchy, zębatki), opcje i **tryb demo**.

- postęp, pozostały czas, warstwa X/Y, godzina zakończenia, filament, wysokość Z
- temperatury dyszy i stołu (zegary + wykres), wentylator
- podgląd warstwy 2D: suwak warstw, duch poprzednich, kolory wg rodzaju ścieżki z legendą, ruchy jałowe, zoom/przesuwanie, śledzenie dyszy, pełny ekran
- model 3D: obrót i prędkość, pełny/szkielet/punkty, kolor wg wysokości lub rodzaju, wydrukowane vs reszta, widoki (góra/przód/bok/iso), pełny ekran
- ustawienia (zębatka, zapamiętywane): motyw jasny/ciemny/OLED, kolor akcentu, rozmiar interfejsu, animacje, °C/°F, mm/cale, zegar 12/24 h, wybór kart, blokada wygaszania ekranu, dźwięk i powiadomienie po zakończeniu, zmiana IP
- **Tryb demo** („Przeglądaj bez drukarki”): symulowany druk z wbudowanym G-code, temperaturami i listą plików, wszystkie opcje działają. Gdy połączenie z drukarką się nie uda, panel otwiera się w trybie demo z paskiem „Brak połączenia” i przyciskami Ponów / Zmień IP.
- gdy drukarka stoi: lista plików z jej pamięci (podgląd, pobranie, druk)

Adres IP wpisuje się **na stronie**, dopiero wtedy następuje połączenie. Przy kolejnych wizytach panel łączy się sam. Drukarkę można zmienić w ustawieniach (zębatka → **Zmień drukarkę**).

## Wersja na GitHub Pages

Otwórz **[https://krz4czy.github.io/neptune-status/](https://krz4czy.github.io/neptune-status/)** na urządzeniu w tej samej sieci Wi‑Fi co drukarka. Wpisz IP z ekranu drukarki (Ustawienia → Sieć), np. `192.168.1.50` albo `192.168.1.50:7125`, i kliknij **Połącz**.

Żeby to zadziałało, potrzebne są dwie rzeczy.

### 1. CORS w `moonraker.conf`

We Fluidd: **{…} Konfiguracja** → `moonraker.conf`. W sekcji `[authorization]` dopisz (jeśli `cors_domains:` już jest, dodaj tylko linijkę z adresem, z wcięciem). Zapisz i zrestartuj Moonraker:

```ini
[authorization]
cors_domains:
    https://krz4czy.github.io
```

### 2. Mixed content (HTTPS → HTTP)

GitHub Pages jest na `https://`, a drukarka mówi tylko po `http://`. Przeglądarka może zablokować takie połączenie.

- **Najpewniejszy sposób:** otwórz panel z drukarki, `http://IP-DRUKARKI/status.html` (instalacja poniżej). Nie ma wtedy ani mixed content, ani CORS.
- **Chrome na komputerze (Windows / macOS / Linux):** ikona po lewej stronie adresu → Ustawienia witryny → **Niezabezpieczone treści** → **Zezwól** dla `krz4czy.github.io`, potem odśwież. Jeśli Chrome zapyta o dostęp do sieci lokalnej, zezwól.
- **Chrome na Androidzie:** zwykle nie ma tego przełącznika. Nowszy Chrome (od wersji 154, wrzesień 2026) czasem pyta o dostęp do sieci lokalnej — jeśli nie, użyj strony z drukarki.
- **Safari na iPhonie i iPadzie:** blokuje to na stałe, bez ustawienia. Użyj strony z drukarki.

## Instalacja na drukarce (zalecana na telefon i tablet)

Na Windowsie, w PowerShellu (hasło: `makerbase`):

```powershell
scp "$env:USERPROFILE\Downloads\index.html" mks@IP_DRUKARKI:/home/mks/fluidd/status.html
```

Potem otwórz `http://IP_DRUKARKI/status.html`. Panel sam łączy się z tą drukarką, bez wpisywania IP. Fluidd nadal działa pod `http://IP_DRUKARKI/`.

Na iPhonie: Safari → Udostępnij → **Do ekranu początkowego**. Na tablecie z Androidem: Chrome → ⋮ → **Dodaj do ekranu głównego**, a w zębatce na stronie włącz **Tryb oszczędny**.
