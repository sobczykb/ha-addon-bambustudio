# Home Assistant Add-on: Bambu Studio

![Obsługiwane architektury][aarch64-shield]
![Obsługiwane architektury][amd64-shield]

Bambu Studio jest oprogramowaniem do slicowania wydruków 3D firmy Bambu Lab,
dostępnym bezpośrednio przez interfejs Home Assistant.

## O dodatku

Bambu Studio to zaawansowane, open-source oprogramowanie do slicowania,
zawierające przepływy pracy oparte na projektach, zoptymalizowane algorytmy
slicowania oraz intuicyjny interfejs graficzny.

Obraz bazowy: [linuxserver/bambustudio](https://hub.docker.com/r/linuxserver/bambustudio)

## Instalacja

1. W interfejsie Home Assistant przejdź do **Ustawienia → Dodatki**.
2. Kliknij przycisk **Sklep z dodatkami** (prawy dolny róg).
3. Kliknij menu (⋮) → **Repozytoria** i dodaj URL tego repozytorium.
4. Znajdź addon **Bambu Studio** i kliknij **Zainstaluj**.

## Konfiguracja

```yaml
puid: 1000
pgid: 1000
timezone: "Europe/Warsaw"
dark_mode: false
```

### Opcje

| Opcja       | Opis                                              | Domyślna       |
|-------------|---------------------------------------------------|----------------|
| `puid`      | ID użytkownika systemu (PUID)                     | `1000`         |
| `pgid`      | ID grupy systemu (PGID)                           | `1000`         |
| `timezone`  | Strefa czasowa (np. `Europe/Warsaw`)              | `Europe/Warsaw`|
| `dark_mode` | Włącz tryb ciemny                                 | `false`        |

## Dostęp

Po uruchomieniu addon jest dostępny przez:
- **Panel boczny Home Assistant** (Ingress) — zalecane
- Bezpośrednio pod adresem `http://TWOJ-IP-HA:3000`
- HTTPS: `https://TWOJ-IP-HA:3001`

## Przechowywanie danych

Konfiguracja i projekty Bambu Studio są zapisywane w folderze
`/addon_configs/<slug>/config` na hoście Home Assistant.

## Wymagania systemowe

- **RAM**: minimum 2 GB (zalecane 4 GB)
- **Dysk**: minimum 2 GB wolnego miejsca
- **Architektura**: `amd64`, `aarch64`

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
