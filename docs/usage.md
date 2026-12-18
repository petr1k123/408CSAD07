# Використання

1. Відкрити репозиторій у VS Code, увімкнути Copilot Chat у режимі Agent.
2. Запустити `.github/prompts/init.prompt.md` (orchestrator) або окремі команди.
3. Локально: `./ci.sh` (Linux/macOS) чи `ci.bat` (Windows), далі `python scripts/check.py`.
4. CI: workflow `.github/workflows/ci.yml` запускається на push і pull request
   до `develop` та `master` на ubuntu-latest, windows-latest і macos-latest.
