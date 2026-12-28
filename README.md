# ESPHome Cloud Builder

🇵🇱 Polski | [🇬🇧 English](README.en.md)

**Kompiluj firmware ESPHome w chmurze, w przeglądarce, bez instalowania czegokolwiek na swoim komputerze.**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/anglerCezary/esphome-cloud-builder)

To repozytorium uruchamia **ESPHome Device Builder** (dawniej ESPHome Dashboard) w GitHub Codespaces. Dostajesz tymczasowy komputer w chmurze z gotowym ESPHome, kompilujesz konfigurację i pobierasz plik `.bin`.

- Wersja ESPHome jest przypięta (obecnie **2026.12.2**), więc kompilacje są powtarzalne.
- Możesz ją zmienić na dowolną inną, edytując jedną linię.
- W edytorze możesz poprosić o pomoc agenta AI.

## 💡 Dla kogo?

**Przyda się, jeśli:**
- masz słaby sprzęt (Chromebook, tablet, stary laptop),
- uczysz się ESPHome i nie chcesz niczego instalować,
- chcesz sprawdzić konfigurację YAML albo przetestować inną wersję ESPHome,
- pracujesz w zespole i wszyscy mają używać tej samej wersji.

**Nie zastąpi:**
- flashowania przez USB i OTA, bo to robisz ze swojego komputera ([jak?](#5-wgraj-firmware-na-urządzenie)),
- integracji z Home Assistant.

**Potrzebujesz tylko** przeglądarki, internetu i darmowego konta GitHub. Nie musisz mieć Home Assistant, Pythona ani Dockera.

## 📖 Jak używać

### 1. Uruchom środowisko

Kliknij przycisk **Open in GitHub Codespaces** na górze strony i potwierdź utworzenie codespace'a. Możesz też użyć przycisku **Code → Codespaces → Create codespace on main**:

<img width="900" alt="Tworzenie codespace'a na stronie repozytorium" src="https://github.com/user-attachments/assets/697140ab-390e-4d05-9f63-8b75f5727ec1" />

### 2. Poczekaj na dashboard

Po kilku minutach ESPHome Device Builder powinien otworzyć się w nowej karcie. Jeśli tak się nie stanie, zezwól przeglądarce na wyskakujące okna albo wejdź w edytorze w zakładkę **Porty** (Ports), najedź na wiersz **ESPHome Device Builder (6052)** i kliknij ikonę globusa.

<img width="900" alt="Edytor Codespaces z zakładką Porty i czatem agenta AI" src="docs/codespace.png" />

Tak wygląda dashboard po pierwszym uruchomieniu:

<img width="900" alt="ESPHome Device Builder po pierwszym uruchomieniu" src="docs/dashboard.png" />

### 3. Dodaj konfigurację

Wybierz jeden ze sposobów:

- **Nowe urządzenie:** kliknij **Utwórz urządzenie** i przejdź przez kreator.
- **Masz już plik YAML:** przeciągnij go do katalogu `esphome/` w edytorze.
- **Ręcznie:** utwórz plik, np. `esphome/moj-esp32.yaml`:

```yaml
esphome:
  name: moj-esp32

esp32:
  variant: esp32

# Logi
logger:

# API Home Assistant
api:
  encryption:
    key: !secret api_key

# OTA szyfrowane tym samym kluczem co API
ota:
  - platform: esphome
    encryption:

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

oraz plik `esphome/secrets.yaml` z hasłami:

```yaml
wifi_ssid: "MojaWiFi"
wifi_password: "mojehaslo"
api_key: "WKLEJ_KLUCZ"   # wygeneruj w terminalu: openssl rand -base64 32
```

> 🔒 `secrets.yaml` jest w `.gitignore`, więc nie trafi do repozytorium. Pozostałe pliki YAML nie są ignorowane. Nie wpisuj w nich haseł ani kluczy, jeśli chcesz je zapisać w publicznym repozytorium.

### 4. Skompiluj i pobierz firmware

1. Otwórz urządzenie w dashboardzie i kliknij **Instaluj** (Install).
2. Rozwiń **Opcje zaawansowane** (Advanced options) i wybierz **Download firmware binary**.

   <img width="500" alt="Opcje zaawansowane, a potem Download firmware binary" src="docs/install.png" />

3. Poczekaj na koniec kompilacji. Pierwsza trwa dłużej, bo pobierają się narzędzia ESP-IDF.
4. Wybierz **Obraz fabryczny** (Factory image) i zapisz plik `.bin`.

   <img width="700" alt="Wybór pliku do pobrania po kompilacji" src="docs/download.png" />

Opcja **Aktualizacja OTA** służy do urządzeń, na których ESPHome już działa.

### 5. Wgraj firmware na urządzenie

Codespace działa w chmurze, więc **nie widzi** Twoich portów USB ani sieci domowej. Pobrany plik wgraj ze swojego komputera jedną z metod:

**ESPHome Web** (w przeglądarce, bez instalacji)
1. Otwórz https://web.esphome.io w Chrome lub Edge.
2. Podłącz ESP przez USB, kliknij **Connect** i wybierz port.
3. Kliknij **Install**, wskaż pobrany plik `.bin` i potwierdź.

**ESP_Flasher** (aplikacja na Windows, macOS i Linux)
1. Pobierz program: https://github.com/Jason2866/ESP_Flasher/releases
2. Wybierz port i plik `.bin`, a potem kliknij **Flash ESP**.

**esptool** (dla zaawansowanych, przykład dla ESP32)
```bash
pip install esptool
esptool --port /dev/ttyUSB0 write-flash 0x0 firmware.factory.bin
```

### 6. Posprzątaj

Zapisz na swoim komputerze pliki YAML i `.bin`, które chcesz zachować, a potem usuń codespace na https://github.com/codespaces (**⋯ → Delete**).

Zatrzymany codespace nadal zużywa darmowy limit miejsca. GitHub domyślnie usuwa go po 30 dniach bezczynności, razem z plikami. Darmowe konto ma miesięcznie 120 godzin rdzeniowych (60 godzin na maszynie 2-rdzeniowej) i 15 GB-miesięcy miejsca ([aktualne limity](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)).

## 📌 Zmiana wersji ESPHome

Projekt celowo nie używa obrazów `latest` ani `stable`. Wersję określa ta linia w `docker-compose.yml`:

```yaml
image: ghcr.io/esphome/esphome:2026.12.2
```

1. Sprawdź dostępne wersje: https://github.com/esphome/esphome/releases
2. Zmień numer w `docker-compose.yml`.
3. Uruchom w terminalu:
   ```bash
   docker compose up -d
   ```

> ⚠️ Wersje starsze niż 2026.6 mają stary dashboard, więc przyciski będą się nazywać inaczej. Spośród nowszych wybieraj 2026.11.3 lub późniejszą, bo naprawia krytyczną lukę bezpieczeństwa w Device Builderze.

Nie chcesz edytować pliku? Napisz agentowi AI, co ma zmienić:

<img width="900" alt="Prośba do agenta AI o zmianę wersji" src="https://github.com/user-attachments/assets/f45b01fe-eeb9-4508-a791-08b1f14fcfbd" />
<img width="900" alt="Zmiana wykonana przez agenta AI" src="https://github.com/user-attachments/assets/69e2156a-1331-41c6-93a3-38ca3adeeffe" />

## 🛠️ Rozwiązywanie problemów

**Dashboard się nie otwiera.** Sprawdź w terminalu, czy kontener działa: `docker compose ps`. Jeśli go nie ma, uruchom `docker compose up -d`.

**Dashboard się ładuje, ale nie łączy (błąd 403 / WebSocket).** Device Builder sprawdza domenę, z której się łączysz. Dla Codespaces ustawia ją `docker-compose.yml` w zmiennej `ESPHOME_TRUSTED_DOMAINS`. Na innej platformie dopisz tam jej domenę.

**Stara konfiguracja się nie kompiluje.** Składnia ESPHome zmienia się między wersjami. Sprawdź [listę zmian](https://esphome.io/changelog/) albo ustaw wersję, na której konfiguracja działała.

**Gdzie się podział Gitpod/Ona?** Ona Cloud (dawniej Gitpod) zostało wyłączone 31.10.2026, więc projekt działa teraz w GitHub Codespaces.

## 📚 Linki

- [Dokumentacja ESPHome](https://esphome.io)
- [Forum Home Assistant, dział ESPHome](https://community.home-assistant.io/c/esphome)
- [Polskie forum arturhome.pl](https://forum.arturhome.pl/)
- [ESP_Flasher](https://github.com/Jason2866/ESP_Flasher)

## 🙏 Podziękowania

- [@benzino77](https://github.com/benzino77) za inspirację projektem [tasmocompiler](https://github.com/benzino77/tasmocompiler), dzięki któremu odkryłem platformy cloud development
- [Zespół ESPHome](https://esphome.io) za fantastyczne narzędzie
- [Jason2866](https://github.com/Jason2866) za ESP_Flasher
- Społeczność ESPHome i Home Assistant za nieustającą pomoc

## Licencja

[MIT](https://opensource.org/licenses/MIT): możesz używać, kopiować i modyfikować, także komercyjnie, jeśli zachowasz informację o autorze. Bez gwarancji, używasz na własną odpowiedzialność.
