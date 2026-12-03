# 🚀 Zaawansowany poradnik (Git CLI, Konflikty i Automatyzacja)

Ten przewodnik jest rozwinięciem podstawowego tutorialu. Znajdziesz tu instrukcje pracy lokalnej z terminala, rozwiązywania konfliktów podczas łączenia gałęzi oraz bezpiecznego cofania zmian.

---

## 💻 1. Praca lokalna z terminala (Git CLI)

Zamiast edytować pliki wyłącznie w przeglądarce, możesz pobrać repozytorium na dysk i pracować w dowolnym edytorze (np. VS Code):

```bash
# 1. Pobranie repozytorium na komputer
git clone https://github.com
cd sandbox

# 2. Pobranie najnowszych zmian z main i utworzenie nowego brancha
git checkout main
git pull origin main
git checkout -b feat/nowy-modul

# 3. Dodanie zmian i wypchnięcie gałęzi na GitHuba
git add .
git commit -m "feat: dodano nowy modul narzedziowy"
git push -u origin feat/nowy-modul
```

---

## ⚔️ 2. Rozwiązywanie konfliktów (Merge Conflicts)

Konflikt pojawia się, gdy dwie osoby zmienią tę samą linijkę w tym samym pliku na różnych branchach (np. w `README.md` lub `.github/workflows/ci.yml`).

### Jak go rozwiązać:
1. W otwartym Pull Requeście kliknij przycisk **Resolve conflicts** (jeśli jest dostępny w przeglądarce) lub zaktualizuj swój branch lokalnie:
   ```bash
   git checkout twoj-branch
   git fetch origin
   git merge origin/main
   ```
2. Git oznaczy sporne miejsca w pliku w następujący sposób:
   ```text
   <<<<<<< HEAD
   Twój kod z obecnego brancha
   =======
   Kod, który trafił wcześniej na main
   >>>>>>> main
   ```
3. Usuń znaczniki `<<<<<<<`, `=======`, `>>>>>>>`, zostaw docelową wersję kodu (albo połącz obie), zapisz plik i zatwierdź rozwiązanie konfliktu:
   ```bash
   git add .
   git commit -m "fix: rozwiazano konflikt z main"
   git push
   ```

---

## ⏪ 3. Bezpieczne cofanie zmian

* **Cofnięcie jednego zmergowanego Pull Requesta:**
  Wejdź w zakładkę **Pull requests** -> **Closed**, otwórz wybrany PR i kliknij przycisk **Revert** na dole. GitHub utworzy nowy PR odwracający dokładnie tamte zmiany, bez psucia historii.
* **Wycofanie ostatniego commita lokalnie (przed pushem):**
  ```bash
  git reset --soft HEAD~1
  ```
  *(Cofa sam commit, ale zachowuje Twoje zmiany w plikach na dysku).*

---

## 🧪 4. Dobre praktyki dla CI/CD i Release'ów

* **Utrzymuj szybkość testów:** Każdy skrypt dopisany do `.github/workflows/ci.yml` powinien wykonywać się poniżej 1–2 sekund. Unikaj nieskończonych pętli (`while true`) bez warunku wyjścia.
* **Wersjonowanie semantyczne (SemVer):** Przy tworzeniu nowych wydań w sekcji **Releases** trzymamy schemat `vMAJOR.MINOR.PATCH`:
  * `v1.0.0` – duże zmiany i przełomowe funkcje
  * `v1.1.0` – nowe foldery i moduły kompatybilne wstecz
  * `v1.1.1` – drobne poprawki błędów (bugfixy) i aktualizacje dokumentacji
