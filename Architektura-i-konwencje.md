# 🏗️ Architektura i konwencje kodu

Aby utrzymać porządek przy dużej liczbie małych skryptów, trzymamy się poniższego podziału katalogów oraz standardów kompilacji.

---

## 📂 Mapa katalogów

* **`api/`** – komunikacja sieciowa, autoryzacja, cache, rate limiting, webhooki (`webhooks/`) oraz warstwy pośrednie (`middleware/`).
* **`bots/`** – logika botów tekstowych, parsery komend i auto-respondery.
* **`console/`** – narzędzia CLI, obsługa argumentów wywołania i formatowanie wyjścia w terminalu.
* **`core/`** – niskopoziomowe struktury danych (kolejki, stosy, bufory cykliczne), sumy kontrolne i logi audytowe.
* **`data/`** – pliki danych (`.json`, `.csv`) oraz parsery i serializatory tych formatów.
* **`security/`** – szyfrowanie, generatory tokenów i funkcje skrótu (hashujące).
* **`shaders/`** – kod shaderów graficznych (`.hlsl`).
* **`src/`** – główne moduły systemowe, wielowątkowość, szyny zdarzeń i informacje o wersji.
* **`utils/`** – uniwersalne funkcje pomocnicze, operacje bitowe, statystyki matematyczne i walidatory.

---

## ⚙️ Wymagania środowiska CI (`.github/workflows/ci.yml`)

Wszystkie skrypty testowane automatycznie uruchamiane są na systemie **Ubuntu Latest** w następujących wersjach:
* **Lua:** `lua5.4`
* **Python:** `Python 3.12`
* **C:** `gcc` (standard C11/C17)
* **C++:** `g++ -std=c++17` (z flagą `-pthread` dla kodu wielowątkowego)

Dodając nowy plik, pamiętaj o dopisaniu go do odpowiedniej sekcji w pliku `.github/workflows/ci.yml`!
