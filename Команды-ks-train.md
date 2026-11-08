# Команды ks-train

Обучение, оценка и проверка моделей, проверка пакета, APT-репозиторий и ворота покрытия собраны в одной программе `ks-train` ([crates/ks-train](https://github.com/olegius88/keyswitch/tree/main/crates/ks-train)); выпуск — программа `ks-release` из того же крейта. Повторы движка — программы крейта [ks-replay](https://github.com/olegius88/keyswitch/tree/main/crates/ks-replay).

```bash
cargo build --profile train -p ks-train      # target/train/ks-train и target/train/ks-release
```

CI и сборка пакета вызывают её и так: `cargo run --release -p ks-train --bin ks-train -- <команда> ...`. Почти каждой команде нужен `--tree <корень репозитория>`. Частные данные (корпуса, журналы доступа к test, реальный набор текста) лежат вне репозитория, их пути задаются параметрами. Полный список параметров каждой команды — в заголовке [crates/ks-train/src/main.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-train/src/main.rs); как команды складываются в цикл обучения — [docs/model-cycle.md](https://github.com/olegius88/keyswitch/blob/main/docs/model-cycle.md).

## Контекстная модель и модель префиксов

| Команда | Что делает |
| --- | --- |
| `doctor --tree . [--corpus <корпус>] [--ledger <журнал>] [--stage <имя>...]` | Какие шаги цикла можно выполнить на этой машине и чего не хватает |
| `base freeze\|reconcile\|technical\|merge\|inventory --tree . ...` | Основа корпуса из закреплённых открытых источников; нужна только при смене источников |
| `holdout --tree . ...` | Новый test к замороженному корпусу из источников, которых не читал ни один прежний test |
| `fitting --tree . ...` | Расширение `train`, `development` и `calibration` короткими предложениями, test не трогается |
| `fit --tree . --corpus <корпус> --output <каталог> [--recipe] [--ledger] [--jobs N] [--stages <папка>]` | Обучение кандидата контекстной модели и его печать; test не читается |
| `prefix --tree . --output <каталог> [--recipe] [--reuse-installed] [--jobs N]` | Обучение модели префиксов; `--reuse-installed` берёт установленную, если её печать сходится с деревом |
| `carry --tree . --pair <пара> --refit <голова>... --output <файл>` | База для нового обучения: выпущенная пара без весов названных голов |
| `compare --tree . --corpus <корпус> --artifact ИМЯ=ПУТЬ... [--output] [--jobs N]` | Сравнение моделей на `calibration` и `development` |
| `evaluate --tree . --candidate --seal --prefix-candidate --prefix-seal --corpus --output [--split development\|test]` | Оценка последовательностей через движок против замороженной базовой пары; `test` читается один раз, через журнал доступа |
| `devchat --tree . --split dev\|test --directory <сообщения> --candidate <файл> --output <файл>` | Стенд переписки разработчиков с планками F1 и F3 |
| `promote --tree . --candidate --prefix-candidate --corpus --report --released --devchat [--field-root] [--check-only]` | Все проверки, один раз запечатанный test, test переписки, установка пары и квитанция |
| `verify --tree . [--evidence-only] [--report <файл>]` | Проверка квитанции установленной пары: числа и пороги пересчитываются |
| `engine boundary\|prefix --tree . --verify\|--refresh-runtime\|--output <файл>` | Повторы моделей границ и префиксов на движке; `--refresh-runtime` пересобирает отчёт и кладёт прежний в историю под его хешем; если повтор дал тот же отчёт, ничего не меняется |

Подробно — [[Обучение контекстной модели]] и [[Проверка и установка модели]].

## Другие модели и таблицы

| Команда | Что делает |
| --- | --- |
| `boundary --tree . --freeze\|--train\|--test\|--verify\|--promote` | Модель границ boundary-v2; `--verify` обучает её заново и сверяет файлы в `model/boundary_v2` байт в байт |
| `ortho --tree . --fit\|--test\|--verify\|--promote` | Орфотактическая модель; `--verify` повторяет её байт в байт |
| `ortho --tree . --inputs` / `--freeze-inputs --output <папка>` | Входные данные орфотактической модели: сверка с замороженными или новое поколение |
| `intent --tree . --verify` | Intent-модель KSLM обучается заново и сверяется байт в байт: файл модели, манифест, отчёт теста |
| `intent --tree . --evaluate --strict --output <файл>` | Строгая проверка: происхождение, пересчёт манифеста настоящим кодом программы, настоящий детектор на внешних корпусах; около минуты |
| `intent --tree . --preseal\|--freeze --output <файл>` | Квитанции внешних корпусов до обучения |
| `intent --tree . --fit`, `--reject --version N --strict-report <файл>`, `--probe` | Обучение нового поколения, отказ кандидату, замер этой машины |
| `detector --tree . [--sample N] [--dictionary-sample N] [--strict]` | Ворота детектора на установленных словарях (нужны `hunspell-en-us`, `hunspell-ru`, `onboard-data`) |
| `typo-frequency --tree . [--private <папка>] [--verify]` | Таблицы опечаток `resources/typo-frequency-*.bin` |
| `supplement --tree . --verify` или `--input <файл>` | Дополнение русского словаря и его квитанция |
| `prefix-corpus --tree . [--freeze <папка>]` | Корпус модели префиксов: сборка заново и сверка с `model/prefix_v1` или новое поколение (нужна `KEYSWITCH_HUNSPELL_PATH=model/intent_v1/sources/hunspell`) |
| `typo-evaluation synthetic\|clean\|field\|all --tree . ...` | Замер исправления опечаток на разработочных частях и на реальном наборе |

## Данные для обучения

| Команда | Что делает |
| --- | --- |
| `messages`, `terms`, `alnum`, `short`, `sources`, `select` | Сообщения из ru.stackoverflow, Tatoeba и UD Russian-Taiga, таблицы частот, отбор сообщений одного класса, список авторов |
| `devchat-messages` | Комментарии для стенда переписки разработчиков |
| `capture` | Вопросы, которые движок задаёт модели, пока набирается публичный текст; кадры голов |
| `mixed` | Публичный текст, набранный так, как человек переключает раскладки, через движок; итоговый текст против задуманного |

Части `test` эти команды не печатают.

## История

| Команда | Что делает |
| --- | --- |
| `archive --tree .` | Сторожит файлы семейств, которые больше не обучаются (`boundary_v1`, `context_v1`, `context_v2`, `ortho_v2`). Отчёт `model/boundary_v1/engine-regression.json` пересобирает каждый выпуск, поэтому он в запись не входит; новый файл в истории отчётов движка проходит, только если назван своим хешем (`<sha256>.json`) |
| `retired boundary-v1\|context-v2\|ortho-v2\|prefix-v1 --tree . [--replay]` | Улики отвергнутой модели; с `--replay` — её новое обучение и тест, сравнение с замороженными файлами байт в байт |
| `retired context-corpus --tree .` | Пересборка квитанции разбиения фраз |
| `retired context-engine --tree . [--output <файл>]` | Три варианта context-v2 на сегодняшнем движке |

## Пакет, выпуск, CI

| Команда | Что делает |
| --- | --- |
| `gates --tree .` | Ворота пакета: улики всех установленных и отвергнутых моделей, ни одной строки test; запускается перед сборкой пакета Debian |
| `licenses --tree . [--verify]` | Лицензии зависимостей в `packaging/third-party-licenses/` по `Cargo.lock` |
| `deb-check --tree . <пакет.deb>` | Содержимое пакета: модели — те же байты, что в дереве, лицензии, источник APT и ключ, программа запускается и загружает модель |
| `apt-build --tree . --repository <папка> --package <файл.deb>... [--passphrase-file <файл>]` | Сборка и подпись APT-репозитория |
| `apt-verify --tree . --repository <папка> --expect-version <версия> [--public-key <файл>]` | Проверка готового репозитория так, как его читает установленная система |
| `coverage-gate --tree . --report <отчёт>...` | Ворота покрытия по отчётам `cargo llvm-cov` с трёх систем |

`ks-release --version X.Y.Z [--candidate N] [--dry-run] [--skip-checks] [--skip-ci] [--remote origin] [--branch main] [--field-root <дерево>] [--field-released <папка>] [--field-released-speller <папка>] [--message-file <файл>]` — выпуск целиком, см. [[Сборка, CI и выпуск]].

## Программы ks-replay

```bash
cargo build --profile parity -p ks-replay --bins     # target/parity/ks-replay, ks-trace, field-gate
```

| Программа | Что делает |
| --- | --- |
| `ks-replay <поток.jsonl> <отчёт.json> [--limit N] [--compare <эталон.json>] [--speller]` | Печатает каждый поток через движок в модель поля, пишет каждое слово в отчёт и при `--compare` сравнивает с эталоном построчно. `FIELD_DEBUG=1` пишет технический журнал движка рядом с отчётом |
| `ks-trace <трасса.json.gz> [--verbose]`, `ks-trace --all <папка> [--jobs N] [--report <файл>] [--strict]` | Сверяет движок с трассами движка на Python: те же вызовы бэкенда в том же порядке |
| `field-gate --root <дерево с набором> --released <отчёты прошлого выпуска> [--speller] [--jobs N]` | Барьер набора пользователя: ни одно слово, которое прошлый выпуск делал правильно, не выходит неправильно |
