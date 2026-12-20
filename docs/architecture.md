# Архітектура агента build-engineer

| Рівень | Файли | Призначення |
|---|---|---|
| manifest | `.github/agents/build-engineer.agent.md` | роль, правила, заборони, критерії завершення |
| skills | `.github/skills/{project-scaffold,build-and-test,github-actions}/SKILL.md` | повторно використовувані інструкції |
| commands | `.github/prompts/*.prompt.md` | іменовані операції користувача |
| orchestrator | `.github/prompts/init.prompt.md` | `git-init → create-project → create-build → create-actions → check` |

Дані між кроками передаються через файлову систему: кожна command перевіряє
наявність файлів попереднього кроку і зупиняється, якщо передумову не виконано.
Команда `check` (`scripts/check.py`) працює лише на читання і повертає код 0 тільки
тоді, коли пройдено всі перевірки.
