# ESPHome Cloud Builder 
## Kompiluj w chmurze dla dowolnej wersji wydania, dzięki platformom cloud development



To repozytorium udostępnia możliwość łatwego uruchomienia **ESPHome Dashboard działający w przeglądarce**, dzięki Docker + devcontainers działającym w chmurze.

**Możesz wybrać konkretną wersją wydania ESPHome edytując plik docker-compose.yml.**

**Możesz konwersować z Agentem AI, który pomoże Tobie w locie.**

Celem jest zapewnienie **łatwych, powtarzalnych i stabilnych kompilacji firmware**, niezależnych od aktualnego wydania ESPHome oraz sprzętu, który już Cię nie ograniczy.

---

## 🤔 Co to jest platforma cloud development
Odkryłem ją (dawno temu) dzieki Gitpod i projektowi [tasmocompiler](https://github.com/benzino77/tasmocompiler)

**Taka platforma to komputer w chmurze, którego obsługa działa w przeglądarce. Ale to też dużo więcej, to całe środowisko programistyczne ze wsparciem AI.**

Wyobraź sobie, że:
- Klikasz link w przeglądarce
- Dostajesz gotowy do użycia komputer z zainstalowanym ESPHome Device Builder
- Kompilujesz firmware bez instalowania czegokolwiek na swoim komputerze
- Wszystko działa w przeglądarce (Chrome, Firefox, Edge) 

**Nie musisz:**
- ❌ Instalować ESPHome na swoim komputerze
- ❌ Posiadać instancji Home Assistant
- ❌ Instalować Pythona, Docker, czy innych narzędzi
- ❌ Martwić się o system operacyjny (działa na Windows, Mac, Linux, ChromeOS)
- ❌ Mieć mocnego komputera (kompilacja odbywa się w chmurze)

**Wystarczy:**
- ✅ Przeglądarka internetowa
- ✅ Darmowe konto na wybranej platformie (GitHub Codespaces)
- ✅ Połączenie z internetem

To jak mieć **tymczasowy komputer do wynajęcia**, który znika po zakończeniu pracy.

---

## 🚀 Jak to działa

- ESPHome uruchamiany jest wewnątrz oficjalnego kontenera Docker
- Obraz kontenera jest przypięty do **konkretnej wersji ESPHome**
- W Codespaces automatycznie uruchamia się kontener z przypisanym portem 6052
- ESPHome Dashboard jest dostępny w przeglądarce internetowej 
- Firmware kompilowany jest **w całości w chmurze**

Nie jest wymagana żadna lokalna instalacja ESPHome, wystarczy dostęp do internetu.

---

## 📖 Jak używać

### 1. Uruchom środowisko w GitHub Codespaces
<img width="1902" height="920" alt="image" src="https://github.com/user-attachments/assets/697140ab-390e-4d05-9f63-8b75f5727ec1" />
<img width="1916" height="920" alt="image" src="https://github.com/user-attachments/assets/9742f883-eeaa-494a-b31f-8d512443fe3a" />


> ℹ️ Gitpod/Ona nie jest już wspierane: Ona Cloud zostało wyłączone 31.10.2026.

### 2. Poczekaj na uruchomienie

Automatycznie:
- Pobierze się obraz Docker z ESPHome (v 2026.12.2)
- Uruchomi kontener z mapowaniem voluminu `/esphome`
- Pozwoli na otwarcie strony z ESPHome Dashboard w przeglądarce pod wskazanym portem

### 3. Dodaj posiadane już pliki YAML do katalogu `esphome/` (działa drag & drop)

Lub

Utwórz nowy plik w katalogu `esphome/`, np. `esphome/moj-esp32.yaml`:

```yaml
esphome:
  name: moj-esp32

esp32:
  variant: esp32

# Enable logging
logger:

# Enable Home Assistant API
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

oraz `esphome/secrets.yaml` (jest w `.gitignore`, więc hasła nie trafią do repozytorium):

```yaml
wifi_ssid: "MojaWiFi"
wifi_password: "mojehaslo"
api_key: "WKLEJ_KLUCZ"   # wygeneruj: openssl rand -base64 32
```

Możesz w trakcie korzystać z narzędzi deweloperskich platformy.

### 4. Skompiluj firmware

- W ESPHome Device Builder otwórz menu swojego urządzenia
- Wybierz **"Install"** → **"Manual download"**
- Poczekaj na zakończenie kompilacji (pierwsza trwa dłużej, bo pobiera się ESP-IDF)
- Wybierz format **Factory** i zapisz plik `.bin` na swoim komputerze

---
## 📌 Przypięcie wersji ESPHome (WAŻNE)

Ten projekt **NIE używa obrazów `latest` ani `stable`**.

Zamiast tego wersja ESPHome jest jawnie określona w pliku `docker-compose.yml`:

```yaml
image: ghcr.io/esphome/esphome:2026.12.2
```



Dzięki temu:
- ✅ Kompilacje są **powtarzalne**
- ✅ Nie ma niespodzianek po aktualizacjach ESPHome
- ✅ Możesz powrócić do starszych wydań

### Jak zaktualizować wersję ESPHome

1. Sprawdź dostępne wersje: https://github.com/esphome/esphome/releases
2. Edytuj `docker-compose.yml` i zmień numer wersji
3. Zrestartuj kontener w terminalu `docker compose down && docker compose pull && docker compose up -d`
### 👥 Nie czujesz się na siłach aby zmieniać plik `docker-compose.yml`? Nic nie szkodzi, napisz Agentowi AI co ma zrobić za Ciebie:
<img width="1904" height="865" alt="image" src="https://github.com/user-attachments/assets/f45b01fe-eeb9-4508-a791-08b1f14fcfbd" />


<img width="1918" height="923" alt="image" src="https://github.com/user-attachments/assets/69e2156a-1331-41c6-93a3-38ca3adeeffe" />


---
## ⚠️ Ważne ograniczenia

### 🚫 Flashowanie NIE JEST MOŻLIWE bezpośrednio

**ESPHome (kontener) działa w chmurze** i **nie ma dostępu** do:
- Twoich lokalnych portów USB (gdzie podłączasz ESP32/ESP8266)
- Twojej sieci lokalnej (gdzie działają urządzenia ESP po WiFi)

### ✅ Co musisz zrobić po kompilacji

Po pobraniu pliku `.bin` z Codespaces, flashowanie wykonaj lokalnie jedną z metod:

#### Metoda 1: ESPHome Web (w przeglądarce, bez instalacji)
1. Otwórz https://web.esphome.io w przeglądarce Chrome/Edge
2. Podłącz ESP przez USB
3. Kliknij "CONNECT" i wybierz port
4. Wybierz pobrany plik `.bin`
5. Kliknij "INSTALL"

#### Metoda 2: ESP_Flasher (polecana - aplikacja desktopowa)
1. Pobierz ESP_Flasher: https://github.com/Jason2866/ESP_Flasher/releases
2. Uruchom aplikację (dostępna dla Windows, macOS, Linux)
3. Wybierz port COM/USB
4. Wybierz pobrany plik `.bin`
5. Kliknij "Flash ESP"

**Zalety:** graficzny interfejs, nie wymaga instalacji Pythona, automatyczna detekcja portów, monitor portu szeregwego)

#### Metoda 3: esptool.py (dla zaawansowanych)
```bash
pip install esptool
esptool --port /dev/ttyUSB0 write-flash 0x0 firmware.factory.bin
```

---

## 💡 Dla kogo jest to rozwiązanie?

### ✅ Idealne dla:
- 🖥️ Osób ze **słabym sprzętem** (Chromebook, tablet, stary laptop)
- 🎓 **Nauki ESPHome** bez skomplikowanej instalacji
- ✅ **Walidacji konfiguracji** YAML
- 🔄 Testowania **różnych wersji** ESPHome
- 👥 **Zespołów** - wszyscy używają tej samej wersji
- 🌍 Pracy **z dowolnego urządzenia** z przeglądarką

### ❌ NIE zastąpi:
- Flashowania przez USB/OTA (potrzebujesz ESP_Flasher lub podobny)
- Pełnej integracji z Home Assistant
- Lokalnego ESPHome z auto-flashowaniem

---


## 🛠️ Rozwiązywanie problemów

### Dashboard się ładuje, ale nie łączy (błąd 403 / WebSocket)
Device Builder sprawdza domenę, z której się łączysz. `docker-compose.yml` ustawia ją dla Codespaces w `ESPHOME_TRUSTED_DOMAINS`. Jeśli używasz innej platformy, dopisz tam jej domenę.

### Zapytaj AI na czacie jeśli napotkasz inne problemy (błędy kompilacji, składni kodu). Podpowie co należy zmienić.

---
**MIT License** - używaj swobodnie!

Co to znaczy:
- ✅ Możesz używać, kopiować, modyfikować
- ✅ Możesz używać komercyjnie
- ✅ Wystarczy zachować informację o autorze
- ❌ Brak gwarancji - używasz na własną odpowiedzialność

Pełna licencja: https://opensource.org/licenses/MIT
---
## 📚 Dodatkowe zasoby

- **Dokumentacja ESPHome:** https://esphome.io
- **Przykłady konfiguracji:** https://esphome.io/guides/
- **Forum społeczności:** https://community.home-assistant.io/c/esphome
- **Forum społeczności PL:** https://forum.arturhome.pl/
- **ESP_Flasher:** https://github.com/Jason2866/ESP_Flasher

---

## 🙏 Podziękowania
- **[@benzino77](https://github.com/benzino77)** - za inspirację poprzez jego świetny projekt [tasmocompiler](https://github.com/benzino77/tasmocompiler)
- **[ESPHome Team](https://esphome.io)** - za fantastyczne narzędzie do programowania ESP32/ESP8266
- **[Jason2866](https://github.com/Jason2866/ESP_Flasher)** - za ESP_Flasher
- **Społeczność ESPHome i Home Assistant** - za nieustającą pomoc w duchu open source

---
