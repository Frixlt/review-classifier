# Contributing & Quality Standards

## Требования к коду

1. **Java 25 LTS & строгое разделение слоёв:**
   - В пакетах `domain` и `application` запрещены зависимости от HTTP, Jackson, SLF4J и файлового I/O.
   - Запрещено использовать `ObjectInputStream` (CWE-502).
   - Запрещены `System.out` / `System.err` в production-коде (`Checkstyle` проверяет автоматически); для аудита и логов используется SLF4J.
2. **Форматирование и статический анализ:**
   - Стиль кода задан [config/checkstyle/checkstyle.xml](config/checkstyle/checkstyle.xml), правилами PMD ([config/pmd/ruleset.xml](config/pmd/ruleset.xml), цикломатическая сложность <= 10), SpotBugs и `.editorconfig`.
   - Автоформатирование выполняется через `make format` (`palantir-java-format`).
3. **Тестирование и покрытие:**
   - Unit-тесты в `unit/` не поднимают HTTP-сервер или внешние порты.
   - Порог покрытия `JaCoCo` >= 80% строк для пакетов `domain` и `application`.

## Локальный цикл перед коммитом

```bash
make install-hooks   # один раз активирует .githooks/pre-commit
make format          # отформатировать исходники
make check           # прогнать все линтеры, тесты, JaCoCo и сборку JAR
```

## Ветвление, коммиты, Pull Request и релизы

1. **Ветвление (GitHub Flow):**
   - Прямые коммиты с новой функциональностью в `main` нежелательны; рабочие изменения вносятся в ветки `feature/*`, `fix/*`, `refactor/*`, `chore/*`.
   - Имена веток формируются в нижнем регистре через дефис (например, `fix/outbox-recovery`, `chore/release-workflow`).
2. **Формат коммитов (Conventional Commits):**
   - `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:` с кратким описанием цели изменения.
3. **Pull Request и Code Review:**
   - Перед слиянием в `main` открывается Pull Request по шаблону `.github/pull_request_template.md` с заполнением чек-листа Definition of Done.
   - Обязательное условие слияния — зелёный прогон `CI Quality Gate` (`verify` и `docker-build`).
   - Комментарии на ревью классифицируются по критичности:
     - `nit` — минорное стилевое замечание, не блокирует слияние;
     - `suggestion` — рекомендация по улучшению дизайна/читаемости;
     - `blocker` — ошибка логики, уязвимость, утечка ПДн или нарушение контракта; требует исправления до merge.
4. **Версионирование и релизы (SemVer):**
   - Версии фиксируются в формате `vMAJOR.MINOR.PATCH` с аннотированными Git-тегами и обновлением `CHANGELOG.md` в формате Keep a Changelog.
