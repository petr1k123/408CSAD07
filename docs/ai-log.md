# Журнал взаємодії з AI

| № | Запит / дія | Результат, помилка | Рішення |
|---|---|---|---|
| 1 | Створити manifest, три skills і шість commands для C++/CMake/GoogleTest | Файли створено; у порожніх рядках YAML і Markdown виявлено нерозривні пробіли (U+00A0) | Прибрати кінцеві пробільні символи в усіх файлах; `ci.yml` знову валідний YAML |
| 2 | `/git-init`, `/create-project`, `/create-build`: код, CMakeLists, тести, ci.sh/ci.bat | Файли створено; `git check-ignore build/` повертає `build/` | Прийняти |
| 3 | Запустити `./ci.sh` | FetchContent не завантажив архів GoogleTest v1.14.0 з github.com (HTTP 403 у мережі середовища), конфігурація перервалась | Не підміняти залежність у CMakeLists: локально передати `-DFETCHCONTENT_SOURCE_DIR_GOOGLETEST=/usr/src/googletest` (пакет libgtest-dev 1.14.0); у CI завантаження працює |
| 4 | Повторно запустити `./ci.sh` | `hello` зібрано, `100% tests passed, 0 tests failed out of 3`, програма вивела `Hello, World!` | Прийняти |
| 5 | `/check` (`python3 scripts/check.py`) | ALL CHECKS PASSED, код 0 | Прийняти |
| 6 | Навмисно зламати перевірку: `windows-latest` → `windows-2019` у ci.yml | `FAIL ci.yml містить windows-latest`, `1 CHECK(S) FAILED`, код 1 | Відновити файл; check знову PASS |
| 7 | Підготувати коміти для Windows-машини | Git у Windows не зберігає біт виконання, тож на ubuntu/macOS `./ci.sh` не запустився б | `git update-index --chmod=+x ci.sh` перед комітом |
