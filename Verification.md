# Проверки 0.1.15

Перед выпуском 0.1.15 прошли следующие проверки:

| Что проверили | Результат |
| --- | --- |
| Python | 474 теста, пропусков нет |
| Изолированные нативные наборы C++ | 24 набора |
| AppImage | 107 проверок |
| Python-код внутри AppImage | 32 модуля совпадают с исходниками |
| Lens на Vulkan | RTX 4060 и llvmpipe: по 120 случаев, 4 SDR-формата, максимальная ошибка канала 1 из 255, без ошибок validation |

Проверяли поведение проектов и экспорта, Qt-интерфейс в режиме offscreen, контроллер камеры, ImGui, SDL и передачу Vulkan-вызовов. Для depth-диагностики прогнали AddressSanitizer и UndefinedBehaviorSanitizer, включая ошибки выделения памяти. По настоящей демке построили и сохранили Follow с проверкой записи и её SHA-256.

Аудит AppImage проверяет содержимое архива, хеши нативных библиотек, соответствие исходникам, запуск интерфейса, CLI/MCP и форму экспорта. Такие тесты не запускают CS2 и не вмешиваются в обычную игровую сессию.

## Что осталось за пределами проверки

В этой версии ещё не завершили свежий сквозной захват демки в игре с проверкой звука. Синтетический Vulkan-тест подтверждает работу прохода на тестовых изображениях, но не весь путь от CS2 до готового ролика. Другие Linux-дистрибутивы и драйверы также не проверены.

Follow нужно просмотреть в игре и проверить по геометрии карты. Тесты построения ключей не подтверждают видимость игрока и свободный маршрут. Захват глубины, собственный depth-based DOF и relighting пока недоступны.

## Повторить проверки

После [подготовки окружения](https://github.com/p01ntov/CS2CameraStudio/wiki/Building), из корня репозитория:

```sh
.venv/bin/python tools/verify_review.py --artifacts "$PWD/.checks/review" --group all
```

Можно выбрать отдельную группу: `python`, `native`, `ui` или `gpu`. Скрипт сохраняет логи и JSON в указанный каталог. Эта команда запускает основной набор офлайн-проверок; число тестов может меняться вместе с кодом. Для неё рабочий каталог и соседний каталог временных тестовых файлов `t` должны находиться на Linux-файловой системе.

Если checkout на NTFS, обычные Python-тесты можно запустить с временными файлами в приватном tmpfs:

```sh
.venv/bin/python tools/linux_staging.py --mount "$PWD/.cache/test-tmp" -- \
  env TMPDIR="$PWD/.cache/test-tmp" QT_QPA_PLATFORM=offscreen PYTHONPATH=src \
  .venv/bin/python -m unittest discover -s tests
```

Требования и срок жизни tmpfs описаны на странице [сборки](https://github.com/p01ntov/CS2CameraStudio/wiki/Building#если-репозиторий-лежит-на-ntfs).

Lens и depth проверяются отдельно:

```sh
.venv/bin/python native/live/tests/run_lens_effects_test.py --validation
.venv/bin/python native/live/tests/run_depth_provenance_test.py --sanitize
```

Для Lens нужны Vulkan ICD, библиотека разработки Vulkan и слой `VK_LAYER_KHRONOS_validation`; для санитайзеров нужен подходящий C++-компилятор.

Аудит собранного AppImage запускай тем же minor-релизом Python, которым его собрали, с установленным PyInstaller:

```sh
.venv/bin/python tools/audit_package.py \
  --source "$PWD" \
  --candidate "$PWD/outputs/CS2-Camera-Studio-x86_64.AppImage" \
  --artifacts "$PWD/.checks/package" \
  --temporary /tmp/cs2-camera-audit
```

Временный путь должен быть коротким. Для `--artifacts` и `--temporary` выбирай Linux-файловую систему: аудиту нужны сокеты и символьные ссылки. Проверки сохраняют свой вывод, Steam и CS2 не запускают.

## Отчёт релиза

[Машиночитаемый отчёт](https://github.com/p01ntov/CS2CameraStudio/blob/main/docs/verification-0.1.15.json) содержит результаты и хеши опубликованного пакета. [Обзор изменений](https://github.com/p01ntov/CS2CameraStudio/blob/main/docs/review-0.1.15.md) объясняет, что вошло в версию. Файлы релиза доступны на странице [0.1.15](https://github.com/p01ntov/CS2CameraStudio/releases/tag/v0.1.15).

[Совместимость и ограничения](https://github.com/p01ntov/CS2CameraStudio/wiki/Compatibility) · [Сборка](https://github.com/p01ntov/CS2CameraStudio/wiki/Building) · [На главную](https://github.com/p01ntov/CS2CameraStudio/wiki/Home)
