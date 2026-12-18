# 408CSAD07 — Hello World (C++17 / CMake / GoogleTest)

Лабораторна робота №1 з дисципліни «Автоматизоване проєктування комп'ютерних систем»,
варіант 7 (C++, CMake, GoogleTest / CTest). Виконав: Заставний П. С., КІ-408.

Проєкт створено AI-агентом `build-engineer` (`.github/agents/build-engineer.agent.md`).

## Запуск агента

У VS Code (Copilot Chat, режим Agent) виконати orchestrator-команду
`.github/prompts/init.prompt.md` — вона по черзі запускає
`git-init → create-project → create-build → create-actions → check`.

## Складання та запуск програми

```bash
./ci.sh          # Linux / macOS
ci.bat           # Windows
python scripts/check.py   # незалежна перевірка, код 0 = ALL CHECKS PASSED
```

Виконуваний файл: `build/hello` (`build/Release/hello.exe` у Windows).
