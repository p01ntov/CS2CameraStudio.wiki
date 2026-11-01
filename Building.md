# Сборка из исходников

Для обычной работы скачай [AppImage](https://github.com/p01ntov/CS2CameraStudio/releases/tag/v0.1.15). Python, Qt и нативные библиотеки уже внутри. Эта страница нужна, если хочешь менять код или собрать приложение сам.

## Что установить

Сборка рассчитана на Linux x86_64. Нужны Python 3.11+, `venv`, `pip`, Git, GCC с поддержкой C++17, `make`, `tar`, `nm` из binutils и заголовки SDL3. Скрипты сами скачивают закреплённые версии нативных зависимостей и проверяют контрольные суммы. Для первого запуска сборки нужен интернет.

FFmpeg и ffprobe нужны при экспорте, Steam и CS2 нужны при работе с демкой. Сборка AppImage игру не запускает и файлы Steam не меняет.

## Собрать AppImage

Выполняй команды из корня репозитория:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[appimage]'
.venv/bin/python native/live/build_live.py
.venv/bin/python native/live/build_overlay.py
.venv/bin/python native/build_motion.py --cache-dir .cache/csdm-motion-capture
.venv/bin/python -c 'from cs2_mvp.discovery import ensure_plugin; ensure_plugin()'
.venv/bin/python tools/build_live_appimage.py
```

Результат появится в `outputs/CS2-Camera-Studio-x86_64.AppImage`. Рядом будет JSON с версией, хешами библиотек и данными о машине, на которой его собрали.

Здесь три отдельные сборки: контроллер камеры, Vulkan-редактор и модуль записи. Последняя команда упаковывает уже готовые библиотеки и проверенный исходный плагин CS Demo Manager. Если пропустить capture-модуль, упаковка завершится ошибкой.

## Если репозиторий лежит на NTFS

При упаковке нужны символьные ссылки Linux. На NTFS без их поддержки используй временную Linux-файловую систему через готовый скрипт:

```sh
.venv/bin/python tools/linux_staging.py --mount "$PWD/.cache/live-appimage" -- \
  .venv/bin/python tools/build_live_appimage.py
```

Для этого нужны util-linux и разрешённые непривилегированные user namespaces. Скрипт монтирует tmpfs только внутри дочернего процесса. По умолчанию он ограничен 3 ГиБ; размер можно изменить через `--size`. Содержимое временного каталога исчезнет после выхода, поэтому готовый AppImage сохраняется в `outputs`, за пределами tmpfs.

Если namespaces отключены, собирай на обычном Linux-разделе. Проблема касается каталога сборки, переносить саму игру для этого не нужно.

## Запустить исходники

После сборки контроллера и редактора:

```sh
.venv/bin/python -m cs2_mvp.live --demo /absolute/path/match.dem
```

Обычную CS2 перед этим закрой. `--windowed` открывает окно 1280×720, `--headless` запускает управление камерой без интерфейса поверх игры, `--no-launcher` оставляет только терминальную сессию.

## Если меняешь шейдер Lens

Готовый SPIR-V уже хранится в репозитории. Для его пересборки нужны `glslangValidator` и `spirv-val`:

```sh
.venv/bin/python native/live/build_lens_shaders.py
.venv/bin/python native/live/build_lens_shaders.py --check
```

Обычная сборка и запуск приложения компилятор шейдеров не требуют.

Дальше: [проверки](https://github.com/p01ntov/CS2CameraStudio/wiki/Verification), [совместимость](https://github.com/p01ntov/CS2CameraStudio/wiki/Compatibility), [устройство записи](https://github.com/p01ntov/CS2CameraStudio/wiki/Native-backend).

Исходники: [настройки Python](https://github.com/p01ntov/CS2CameraStudio/blob/main/pyproject.toml), [упаковщик AppImage](https://github.com/p01ntov/CS2CameraStudio/blob/main/tools/build_live_appimage.py), [Linux staging](https://github.com/p01ntov/CS2CameraStudio/blob/main/tools/linux_staging.py), [лицензии зависимостей](https://github.com/p01ntov/CS2CameraStudio/blob/main/packaging/licenses/NOTICE.md).
