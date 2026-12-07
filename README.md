# Neptune Status

Animowany panel statusu druku dla **Elegoo Neptune 4 Plus** (Klipper + Moonraker).


- animowany pasek postępu, pozostały czas, warstwa X/Y, godzina zakończenia
- temperatury dyszy i stołu z wykresem
- podgląd aktualnej warstwy na żywo z G-code + obracający się model 3D
- gdy drukarka stoi: lista plików z pamięci drukarki z podglądem

## Instalacja (zalecana)

Strona musi być otwierana po **http** z drukarki (GitHub Pages działa po https i przeglądarka blokuje połączenie z drukarką po http).

```powershell
scp "$env:USERPROFILE\Downloads\index.html" mks@IP_DRUKARKI:/home/mks/fluidd/status.html
```
Hasło: `makerbase`. Potem otwórz `http://IP_DRUKARKI/status.html`.
