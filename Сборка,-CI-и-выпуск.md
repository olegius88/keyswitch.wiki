# Сборка, CI и выпуск

## Платформы

| Платформа | Перехват и набор | Раскладка | Окно настроек | Трей | Автозапуск |
| --- | --- | --- | --- | --- | --- |
| Linux, X11 | XRecord — чтение клавиш, XTEST — набор ([x11_backend.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-linux/src/x11_backend.rs)) | XKB | GTK 4 и libadwaita | StatusNotifierItem и DBusMenu | `~/.config/autostart/*.desktop` |
| Linux, Wayland (GNOME Shell, KDE Plasma 6, sway) | Захват evdev и виртуальная клавиатура uinput в отдельном процессе ([wayland_backend.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-linux/src/wayland_backend.rs), [wayland_helper.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-linux/src/wayland_helper.rs)) | Расширение GNOME Shell, служба раскладок KDE, IPC sway | GTK 4 и libadwaita | StatusNotifierItem и DBusMenu | `~/.config/autostart/*.desktop` |
| Windows 10/11 (x64, ARM64, x86) | `WH_KEYBOARD_LL` и `SendInput` ([windows_backend.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-win/src/windows_backend.rs), [windows_native.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-win/src/windows_native.rs)) | `WM_INPUTLANGCHANGEREQUEST` | Win32 | Нативный значок Win32 | Ключ `Run` текущего пользователя |
| macOS 13+ (Apple Silicon, Intel) | Quartz `CGEventTap` и `CGEventPost` ([macos_backend.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-mac/src/macos_backend.rs), [macos_native.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-mac/src/macos_native.rs)) | TIS | AppKit | Строка меню | `~/Library/LaunchAgents/*.plist` |

Особенности:

- **Wayland.** Доступ к клавиатурам один раз включает администратор (`sudo keyswitch --enable-wayland-input`), пакет его не даёт. В других композиторах (Hyprland, labwc, Wayfire) программа не может переключить раскладку и не запускается; диагностика это сообщает. Подробности — в разделе «Wayland» [README](https://github.com/olegius88/keyswitch/blob/main/README.md#wayland).
- **Windows x86.** Обратные вызовы перехвата объявлены как `extern "system"`: на 32-битной Windows это соглашение `__stdcall`, на x64 и ARM64 соглашение одно. Сборку x86 проверяют на 64-битной Windows через WOW64: машины с 32-битной Windows в CI нет.
- **Перехват в Windows** может задержать Enter и Tab до решения о слове. X11 этого не умеет.
- **macOS.** Активный фильтр событий умеет удержать событие. Система сама отключает слишком медленный перехват и сообщает об этом, и бэкенд обязан включить его снова. Нужно разрешение «Универсальный доступ».
- **Права администратора в Windows.** В окнах программ, запущенных с правами администратора, KeySwitch не видит клавиш, если сам не запущен так же.

## Обновления

[crates/ks-updates/src/updates.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-updates/src/updates.rs) ищет последний выпуск на GitHub через 30 секунд после запуска, затем каждые шесть часов. Проверки строгие:

- выпуск не черновик и не предварительный;
- тег вида `vX.Y.Z`;
- адреса страницы и файла совпадают с ожидаемыми, включая адреса после перенаправлений;
- SHA-256 из поля `digest` сходится со скачанным;
- размер ограничен.

Сеть — через WinHTTP в Windows и системный `curl` в Linux и macOS. Windows скачивает установщик **своей архитектуры** (x64, ARM64 или x86 — та, под которую собрана программа, а не та, что у машины) и запускает его тихо. Ubuntu обновляется через APT, программа только сообщает о новой версии. macOS автообновления пока не умеет.

## Профили сборки

Профили объявлены в [Cargo.toml](https://github.com/olegius88/keyswitch/blob/main/Cargo.toml):

| Профиль | Для чего | Как |
| --- | --- | --- |
| `release` | Пакеты | `opt-level = "s"`, полный LTO, одна единица кода, без символов: самый маленький код, который ещё достаточно быстр для одного нажатия за раз |
| `parity` | Повторы и тесты выпуска | `opt-level = 3`, тонкий LTO, отладочные проверки и проверки переполнения включены, паника раскручивается |
| `coverage` | Замер покрытия | Как `parity`, `opt-level = 2`, без LTO |
| `train` | Обучение | Как `parity`, без отладочных проверок и проверок переполнения |

## Пакеты

- **Debian** ([packaging/build-rust-deb.sh](https://github.com/olegius88/keyswitch/blob/main/packaging/build-rust-deb.sh)): `packaging/build-rust-deb.sh dist`. Нужны файлы разработки GTK 4 (`libgtk-4-dev`, `libadwaita-1-dev`). Перед сборкой скрипт запускает `ks-train gates`: без улик моделей и с отвергнутой моделью пакета нет. Потом `cargo build --release -p ks-linux` и сборка пакета: один исполняемый файл `/usr/bin/keyswitch`, ресурсы в `/usr/lib/keyswitch/resources`, расширение GNOME Shell, правило udev для Wayland, man-страница, лицензии. Источник APT и ключ ставятся как conffile. Результат проверяет `ks-train deb-check --tree . <пакет>`: модели в пакете — те же байты, что в дереве, лицензии на месте, источник APT и ключ, программа запускается и загружает свою модель.
- **Windows** ([packaging/build-rust.ps1](https://github.com/olegius88/keyswitch/blob/main/packaging/build-rust.ps1)): `packaging\build-rust.ps1 -Architecture x64|arm64|x86 [-OutputDirectory <папка>]`. Нужны Rust с целью MSVC нужной архитектуры и Inno Setup 6. Скрипт сверяет размер и SHA-256 списков слов с `model/intent_v1/config.json`, собирает `cargo build --release -p ks-win --target <цель>` со статической CRT (программе не нужен распространяемый пакет Visual C++), раскладывает `KeySwitch.exe` и `resources\` в `dist\KeySwitch`, запускает `--diagnose` и требует, чтобы загрузились все модели и UI Automation. Затем установщик Inno Setup ([packaging/windows/KeySwitch.iss](https://github.com/olegius88/keyswitch/blob/main/packaging/windows/KeySwitch.iss)) `KeySwitch-Setup-<версия>-<архитектура>.exe` и переносимый архив `KeySwitch-<версия>-windows-<архитектура>.zip`. Выпуски Windows пока не подписаны сертификатом издателя; правила будущей подписи — в README, раздел «Политика подписи кода».
- **macOS** ([packaging/build-rust-macos.sh](https://github.com/olegius88/keyswitch/blob/main/packaging/build-rust-macos.sh)): `packaging/build-rust-macos.sh dist`, только на Mac. Сборка под macOS 13 и новее (`MACOSX_DEPLOYMENT_TARGET`), бандл `dist/macos-native/KeySwitch.app` и архив `KeySwitch-<версия>-macos-<архитектура>.zip`. Если задан `KEYSWITCH_SIGN_IDENTITY` (и при нужде `KEYSWITCH_SIGN_KEYCHAIN`), бандл подписывается Developer ID с hardened runtime. Без подписи бандл годится только для запуска на своей машине: неподписанный бандл теряет разрешение «Универсальный доступ» при каждом обновлении. Нотаризацию (`notarytool` и `stapler`) делает CI.

Модели, словари и KSLM входят во все пакеты. Rust линкует зависимости статически, поэтому каждый пакет несёт их лицензии. Их пишет `ks-train licenses --tree .` в `packaging/third-party-licenses/` по `Cargo.lock`; `--verify` проверяет, что файлы не устарели.

LogCourier собирается отдельно: `cargo build --release -p logcourier`, установщик Windows — [packaging/build-logcourier.ps1](https://github.com/olegius88/keyswitch/blob/main/packaging/build-logcourier.ps1).

## CI

Один рабочий процесс — [.github/workflows/ci.yml](https://github.com/olegius88/keyswitch/blob/main/.github/workflows/ci.yml) («CI and release»). Он запускается на каждый push в `main`, на теги `v*`, на PR в `main` и вручную.

| Задача | Где | Что делает |
| --- | --- | --- |
| `tests` | `ubuntu-24.04` | На теге — проверка, что тег называет версию из `Cargo.toml`. Тесты крейтов, которым не нужен рабочий стол; трассы движка (`cargo test --release -p ks-replay`); тесты тренера и повторы моделей из файлов репозитория (`boundary`/`ortho`/`intent --verify`, `archive`, `gates`, `licenses --verify`, `retired ... --replay`, сверка квитанций intent-модели с файлами в `model/intent_v1`); Clippy кода Windows для трёх архитектур и кода macOS |
| `windows-installer` | `windows-2025` (x64, x86), `windows-11-vs2026-arm` (arm64) | Сборка на той архитектуре, для которой она: тихая установка, `--version`, `--smoke-ui`, запуск из распакованного архива, `e2e_windows` против установленной программы, удаление (программа и автозапуск должны исчезнуть), обновление поверх опубликованной 0.66.2 так, как это делает её механизм обновления, и проверка, что от 0.66.2 не осталось файлов |
| `deb` | `ubuntu-24.04` | `cargo clippy --workspace --all-targets`, `cargo test -p ks-linux`, сборка пакета, `ks-train deb-check`, установка, `keyswitch --version` и `--diagnose` |
| `linux-e2e` | `ubuntu-26.04` | `packaging/e2e.sh` с собранным пакетом. Образ новее, потому что GTK 4.14 образа сборки отдаёт через AT-SPI скрытое поле как обычный текст |
| `macos` | `macos-26` (arm64), `macos-26-intel` (x86_64) | `cargo test -p ks-mac`, подпись Developer ID (если есть секреты), сборка бандла, запуск `--diagnose`, нотаризация и штамп |
| `logcourier` | `ubuntu-24.04`, `windows-2025` | Clippy, тесты и сборка LogCourier |
| `coverage` | `ubuntu-26.04`, `windows-2025`, `macos-15` | Замер покрытия каждой системы (см. [[Тесты и качество]]) |
| `coverage-gate` | `ubuntu-24.04` | Объединяет отчёты и требует, чтобы каждая строка и ветвление программы выполнились |
| `apt-repository` | `ubuntu-24.04`, только тег `vX.Y.Z` | Подписанный APT-репозиторий на GitHub Pages |
| `publish` | `ubuntu-24.04`, только тег | Выпуск на GitHub со всеми файлами и `SHA256SUMS` |

`apt-repository` и `publish` ждут всех остальных задач. Тег вида `vX.Y.Z-rcN` становится предварительным выпуском: проверка обновлений установленных программ его не видит, и APT-репозиторий не обновляется. Тег `vX.Y.Z` сначала обновляет APT-репозиторий, потом создаёт выпуск со статусом `latest`; если публикация репозитория не удалась, выпуск не создаётся.

## Выпуск

Выпуск — одна команда, `ks-release` ([crates/ks-train/src/bin/ks-release.rs](https://github.com/olegius88/keyswitch/blob/main/crates/ks-train/src/bin/ks-release.rs)):

```bash
cargo build --profile train -p ks-train
target/train/ks-release --version X.Y.Z --dry-run   # проверка подготовки, ничего не пишет
target/train/ks-release --version X.Y.Z --field-root <дерево с набором> --field-released <отчёты прошлого выпуска>
```

Другие параметры: `--candidate N` (тег `vX.Y.Z-rcN`, предварительный выпуск), `--skip-checks`, `--skip-ci`, `--remote` (по умолчанию `origin`), `--branch` (по умолчанию `main`), `--message-file` (своё сообщение коммита).

Шаги (повторный запуск продолжает с места остановки):

1. **Проверка дерева:** версия вида `X.Y.Z`, текущая ветка — `--branch`, тег не опубликован вместе с изменениями в дереве. В дереве нет изменений в файлах, которые выпуск не пишет сам: он пишет только версию, `CHANGELOG.md`, `Cargo.lock` и два отчёта движка с их историей. Всё остальное нужно закоммитить или убрать из дерева до запуска.
2. **Версия** вписывается в `Cargo.toml`, `packaging/keyswitch.1`, `README.md` и `README.en.md`. В README заменяются все вхождения прежней версии, поэтому исторические упоминания там нужно писать без номера текущей версии.
3. **CHANGELOG:** пункты из `## Unreleased` переносятся под заголовок версии с местной датой. Если раздел версии уже есть, кандидат его не трогает, а выпуск ставит в заголовок день публикации.
4. **Заметки выпуска:** `RELEASE_NOTES.md` должен начинаться с `# KeySwitch X.Y.Z`, называть все девять публикуемых файлов и не переносить абзац или пункт списка на следующую строку — GitHub и окно обновления показывают каждый перевод строки. С `--dry-run` команда останавливается здесь.
5. **Проверки** (ниже).
6. **Коммит** «Release KeySwitch X.Y.Z» с пунктами CHANGELOG в теле, если предыдущие шаги что-то изменили, аннотированный тег, отправка ветки с тегом. Если проверки изменили файлы, которые выпуск не пишет, команда останавливается до коммита.
7. **Ожидание** рабочего процесса «CI and release» на теге (до трёх часов).
8. **Проверка** опубликованного выпуска: все девять файлов на месте.

Пишет инструмент только механическую часть. Текст CHANGELOG и заметок выпуска пишется заранее, без них инструмент не запустится. Уже отправленный тег или выпуск команда не откатывает.

### Проверки выпуска

По порядку, до первой неудачи:

1. сборка тренера;
2. движковые повторы с пересборкой отчётов: `dbus-run-session -- ks-train engine boundary --refresh-runtime` и то же для `prefix`. Отчёты зависят от исходников, поэтому их пересобирает сам выпуск, и идёт это первым: все следующие проверки видят то дерево, которое будет закоммичено;
3. `cargo test --profile parity` по крейтам ks-text, ks-lang, ks-context, ks-engine, ks-config, ks-replay, ks-train и logcourier;
4. `ks-train gates`;
5. повторы моделей: `boundary --verify`, `ortho --verify`, `ortho --inputs`, `intent --verify`, строгая оценка intent-модели, `archive`, `retired boundary-v1|context-v2|ortho-v2|prefix-v1 --replay`;
6. барьер набора пользователя (`field-gate`) против отчётов прошлого выпуска, а с `--field-released-speller` ещё раз с Hunspell: без `--field-root` и `--field-released` выпуск не идёт;
7. сборка пакета Debian, `ks-train deb-check` и `packaging/e2e.sh` с этим пакетом.

Что проверяет каждая команда, подробно описано в [docs/verification.md](https://github.com/olegius88/keyswitch/blob/main/docs/verification.md).

## APT-репозиторий

Подписанный репозиторий на GitHub Pages собирают `ks-train apt-build` и проверяет `ks-train apt-verify` в задаче `apt-repository`. Источник (`packaging/debian/keyswitch.sources`) и ключ ставятся пакетом как conffile, ключ — в `/etc/apt/keyrings/`, чтобы `apt remove` без `purge` не ломал `apt update`. В пуле хранятся пакеты пяти последних выпусков. Смена ключа проходит в два выпуска. Всё это — в [docs/apt-repository.md](https://github.com/olegius88/keyswitch/blob/main/docs/apt-repository.md).
