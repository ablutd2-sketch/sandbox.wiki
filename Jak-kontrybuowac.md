# 🤝 Jak kontrybuować w Sandboxie (Poradnik)

W naszym repozytorium pracujemy według profesjonalnego przepływu (**GitHub Flow**). Poniżej znajdziesz dokładną instrukcję, jak dodać nowy plik lub poprawkę.

---

## Krok 1: Załóż Issue (Zadanie)
1. Wejdź w zakładkę **Issues** -> **New issue**.
2. Opisz krótko, co chcesz dodać (np. *„Dodać skrypt `net/url_parser.cpp`”*).
3. Przypisz siebie w polu **Assignees** i zapamiętaj numer zgłoszenia (np. `#15`).

---

## Krok 2: Utwórz nowy branch (gałąź)
Nigdy nie wrzucamy zmian bezpośrednio na `main`.
1. Na głównej stronie repozytorium kliknij przycisk **`main`** (w lewym górnym rogu).
2. Wpisz nazwę nowego brancha według schematu:
   * `feat/nazwa-funkcji` – dla nowych plików i modułów
   * `fix/nazwa-bledu` – dla poprawek istniejącego kodu
   * `docs/opis` – dla zmian w dokumentacji lub `README.md`
3. Kliknij **Create branch from 'main'**.

---

## Krok 3: Dodaj kod i upewnij się, że działa
1. Będąc na swoim branchu, kliknij **Add file** -> **Create new file** i umieść plik w odpowiednim folderze (`api/`, `core/`, `utils/` itd.).
2. **Ważne dla GitHub Actions:** Twój skrypt musi wykonywać się bez błędów i **nie może** czekać na wpisanie danych z klawiatury (`input()` w Pythonie, `io.read()` w Lua czy `std::cin` w C++), ponieważ serwer testowy zawiesi się na oczekiwaniu!

---

## Krok 4: Otwórz Pull Request i zamknij Issue
1. Kliknij żółty przycisk **Compare & pull request**.
2. W polu opisu wpisz magiczne słowo kluczowe z numerem Twojego Issue:
   ```text
   Closes #15
   ```
   *(Dzięki temu GitHub automatycznie zamknie Issue w momencie połączenia kodu).*
3. Poczekaj kilka sekund, aż w sekcji sprawdzania pojawi się zielony znaczek **All checks have passed ✅**.

---

## Krok 5: Code Review i Merge
1. Druga osoba (`@ablutd2-sketch` lub `@przerail7`) sprawdza zmiany w zakładce **Files changed** i zatwierdza je (**Approve**).
2. Kliknij **Merge pull request** -> **Confirm merge**, a następnie **Delete branch**, aby utrzymać porządek w gałęziach.
