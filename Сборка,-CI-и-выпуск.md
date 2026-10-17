# Сборка, CI и выпуск

## Платформы

| Платформа | Перехват и набор | Раскладка | Окно настроек | Трей | Автозапуск |
| --- | --- | --- | --- | --- | --- |
| Linux (X11) | XRecord — чтение клавиш, XTEST — набор ([x11_backend.py](https://github.com/olegius88/keyswitch/blob/main/src/keyswitch/x11_backend.py)) | XKB | GTK4/Libadwaita | StatusNotifierItem и DBusMenu | `~/.config/autostart/*.desktop` |
| Windows 10/11 (x64, ARM64, x86) | `WH_KEYBOARD_LL` и `SendInput` ([windows_backend.py](https://github.com/olegius88/keyswitch/blob/main/src/keyswitch/windows_backend.py), [windows_native.py](https://github.com/olegius88/keyswitch/blob/main/src/keyswitch/windows_native.py)) | `WM_INPUTLANGCHANGEREQUEST` | Tk (`desktop_ui.py`) | Нативный значок Win32 | Ключ `Run` текущего пользователя |
| macOS 13+ (Apple Silicon, Intel) | Quartz `CGEventTap` и `CGEventPost` ([macos_backend.py](https://github.com/olegius88/keyswitch/blob/main/src/keyswitch/macos_backend.py)) | TIS | Tk (`desktop_ui.py`) | Строка меню | `~/Library/LaunchAgents/*.plist` |

Особенности:

- **Wayland** не поддерживается: в нативной сессии Wayland приложение показывает диагностическую ошибку.
- **Windows x86.** На 32-битной Windows вызовы user32 и kernel32 и процедура перехвата должны идти по соглашению `__stdcall`. Поэтому привязки создаются через `stdcall_library()` и `hook_prototype()` из [windows_calls.py](https://github.com/olegius88/keyswitch/blob/main/src/keyswitch/windows_calls.py) (`WinDLL`/`WINFUNCTYPE`); на x64 и ARM64 соглашение одно.
- **Перехват в Windows** может задержать Enter и Tab до решения о слове. X11 этого не умеет.
- **macOS.** Активный фильтр событий умеет удержать событие. Система сама отключает слишком медленный перехват и сообщает об этом, и бэкенд обязан включить его снова. Нужно разрешение «Универсальный доступ».
- **Права администратора в Windows.** В окнах программ, запущенных с правами администратора, KeySwitch не видит клавиш, если сам не запущен так же.

## Обновления

[updates.py](https://github.com/olegius88/keyswitch/blob/main/src/keyswitch/updates.py) ищет последний выпуск на GitHub через 30 секунд после запуска, затем каждые шесть часов. Проверки строгие:

- выпуск не черновик и не предварительный;
- тег вида `vX.Y.Z`;
- адреса страницы и файла совпадают с ожидаемыми, включая адреса после перенаправлений;
- SHA-256 из поля `digest` сходится со скачанным;
- размер ограничен.

Windows скачивает установщик **своей архитектуры** (x64, ARM64 или x86) и запускает его тихо. Ubuntu обновляется через APT. macOS автообновления пока не умеет.

## Пакеты

- **Debian** ([packaging/build-deb.sh](https://github.com/olegius88/keyswitch/blob/main/packaging/build-deb.sh)). Приложение компилируется Nuitka в нативный исполняемый файл: в `/usr/lib/keyswitch` нет `.py` и `.pyc`. Перед сборкой скрипт сам запускает проверки моделей (`verify_context_model.py`, `verify_boundary_v2.py`, `verify_prefix_model.py`, `verify_ortho_model.py` и другие). Пакет ставит источник APT и ключ как conffile. Результат проверяют `tools/verify-native-deb.sh`, `desktop-file-validate` и `lintian`.
- **Windows** ([packaging/build-windows.ps1](https://github.com/olegius88/keyswitch/blob/main/packaging/build-windows.ps1)). Сборка Nuitka под архитектуру того Python, которым запущена сборка, затем переносимый ZIP и установщик Inno Setup ([packaging/windows/KeySwitch.iss](https://github.com/olegius88/keyswitch/blob/main/packaging/windows/KeySwitch.iss)). Скрипт сам проверяет размеры и схемы встраиваемых моделей своими пределами. Если меняется размер или состав ресурсов, эти пределы надо сверить с пределами Python, иначе сборка упадёт уже на теге. Выпуски Windows пока не подписаны сертификатом издателя; правила будущей подписи — в README, раздел «Политика подписи кода».
- **macOS** ([packaging/build-macos.sh](https://github.com/olegius88/keyswitch/blob/main/packaging/build-macos.sh)). Бандл `KeySwitch.app`, подпись Developer ID с entitlements из `packaging/keyswitch.entitlements`, нотаризация `notarytool` и `stapler`. Сборка по тегу без сертификата отказывается публиковаться.

Модели, словари и KSLM входят во все пакеты.

## CI

Три рабочих процесса в [.github/workflows](https://github.com/olegius88/keyswitch/tree/main/.github/workflows).

### `tests.yml` — каждая ветка и PR

| Задача | Где | Что делает |
| --- | --- | --- |
| Tests under coverage, части 1 и 2 | Ubuntu 26.04 | Половина модулей каждая. Часть 1 ещё проверяет типы и гоняет X11 E2E, AT-SPI E2E и трей |
| 100% branch coverage of both parts | Ubuntu | Объединяет покрытие частей и требует 100% |
| Model evidence replay (context, ortho, boundary) | Ubuntu | Повтор доказательств моделей и запреты отклонённых линий |
| Prefix engine replay | Ubuntu | Повтор движка с моделью префиксов |
| Detector and intent-model quality gates | Ubuntu | Ворота детектора и строгий отчёт intent-модели |
| Native Debian package | Ubuntu | Сборка Nuitka, проверка пакета, запуск собранного исполняемого файла |
| Strict Win32 tests and E2E (x64, x86) | Windows Server 2025 | Строгие типы, тесты Win32 со 100% покрытием, сквозная проверка перехвата и `SendInput`; x86 — через WOW64 |
| Native Windows installer (x64, x86) | Windows Server 2025 | ZIP, установщик, тихая установка для пользователя |
| Probe on Windows ARM64 | Windows 11 ARM | То же на нативном ARM64; проба, прогон не роняет |
| Test and build the native macOS application | macOS 26 (arm64 и Intel) | Типы, тесты, подпись, бандл, запуск и диагностика |

### `release.yml` — тег `vX.Y.Z`

То же самое, плюс:

- проверка, что тег совпадает с версией пакета;
- полноценная сборка Windows ARM64 (не проба);
- нотаризация macOS;
- **публикация APT-репозитория** на GitHub Pages до создания выпуска;
- **выпуск** на GitHub со всеми файлами и `SHA256SUMS`.

Если публикация репозитория APT не удалась, выпуск не создаётся.

### `logcourier.yml`

Отдельное приложение LogCourier: `ruff`, `pytest` с покрытием, сборка и проверка замороженного приложения, на Windows — установщик. Запускается только при изменениях в `apps/logcourier/`.

## Выпуск

Выпуск — одна команда, [tools/release.py](https://github.com/olegius88/keyswitch/blob/main/tools/release.py):

```bash
python3 tools/release.py --version X.Y.Z --dry-run   # проверка подготовки, ничего не пишет
python3 tools/release.py --version X.Y.Z
```

Шаги (каждый повторяем, повторный запуск продолжает с места остановки):

1. **Проверка дерева:** ветка `main`, тег свободен.
2. **Версия** вписывается в `pyproject.toml`, `src/keyswitch/__init__.py`, `packaging/keyswitch.1`, `tests/test_detector_engine_branches.py`, `README.md`, `README.en.md`. В README заменяются все вхождения прежней версии, поэтому исторические упоминания там нужно писать без номера текущей версии.
3. **CHANGELOG:** пункты из `## Unreleased` переносятся под заголовок версии с датой.
4. **Заметки выпуска:** `RELEASE_NOTES.md` должен начинаться с `# KeySwitch X.Y.Z`, называть все публикуемые файлы и не переносить абзац или пункт списка на следующую строку — GitHub и окно обновления показывают каждый перевод строки.
5. **Проверочный контур** — [tools/release_pipeline.py](https://github.com/olegius88/keyswitch/blob/main/tools/release_pipeline.py), профиль `release` (ниже).
6. **Коммит** «Release KeySwitch X.Y.Z», тег, отправка.
7. **Ожидание** рабочего процесса `release.yml`.
8. **Проверка** опубликованного выпуска: все файлы на месте.

Пишет инструмент только механическую часть. Текст CHANGELOG и заметок выпуска пишется заранее, без них инструмент не запустится.

Отчёты движковых повторов хешируют все `src/keyswitch/*.py`, включая `__init__.py` с номером версии. Поэтому порядок такой:

1. поднять версию;
2. пересобрать отчёты: `evaluate_boundary_engine.py --refresh-runtime` и `evaluate_prefix_engine.py --refresh-runtime`;
3. запустить `release.py` — он увидит, что версия уже стоит, и продолжит.

Если ожидание сборок на GitHub не уложилось в срок (`gh timed out`), выпуск обычно всё равно публикуется. Проверить можно командой `gh release view vX.Y.Z` или повторным запуском `release.py`.

### Проверочный контур

`release_pipeline.py` запускает проверки отдельно от терминала, параллельно и с учётом памяти:

```bash
python3 tools/release_pipeline.py start --profile release     # в фоне
python3 tools/release_pipeline.py status dist/release-pipeline/<прогон>
python3 tools/release_pipeline.py wait dist/release-pipeline/<прогон>
python3 tools/release_pipeline.py phases                       # таблица этапов
```

Профили:

- `quick` — среда, входы моделей, типы, покрытие, ворота детектора, метаданные выпуска;
- `app` — `quick` плюс строгий отчёт моделей, сквозные проверки X11 и трея, сборка и проверка пакета, запуск собранного приложения, барьер набора пользователя;
- `release` — все этапы, включая повторы моделей.

Устройство:

- **Этапы.** У каждого есть срок, оценка памяти и, если нужно, «дорожка». Этапы, которые делят дисплей, идут по очереди; этапы, которые меряют задержки, идут в одиночку.
- **Память.** Планировщик пускает этап, только если свободной памяти хватает с запасом.
- **Повторное использование.** Строгий отчёт моделей и повторы берутся из прошлого прогона, если совпадают привязки и входы.
- **Каталог прогона.** `dist/release-pipeline/<прогон>/` содержит `state.json` (живое состояние), журналы этапов в `phases/`, артефакты и в конце `SUMMARY.md`.

Что проверяет каждый профиль и что делать после сбоя, подробно описано в [docs/verification.md](https://github.com/olegius88/keyswitch/blob/main/docs/verification.md).

## APT-репозиторий

Подписанный репозиторий на GitHub Pages собирают `tools/apt_repository.py` (`build`, `verify`) в задаче `apt-repository`. Источник (`packaging/debian/keyswitch.sources`) и ключ ставятся пакетом как conffile, ключ — в `/etc/apt/keyrings/`, чтобы `apt remove` без `purge` не ломал `apt update`. В пуле хранятся пять последних версий. Смена ключа проходит в два выпуска. Всё это — в [docs/apt-repository.md](https://github.com/olegius88/keyswitch/blob/main/docs/apt-repository.md).
