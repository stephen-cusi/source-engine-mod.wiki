# Инструкции по сборке Source Engine (RU)

[English version](Source-Engine-(EN))

## Linux

### Ubuntu 18.04 (bionic) / Debian 10 (buster)

#### Подготовка

- Установите `git` и клонируйте репозиторий командой `git clone --recursive --depth 1`.
- Добавьте архитектуру `i386` в dpkg командой `dpkg --add-architecture i386`.
- Установите пакеты `build-essential gcc-multilib g++-multilib pkg-config ccache`.

#### Необходимые зависимости

- `libsdl2-dev:i386 libfreetype6-dev:i386 libfontconfig1-dev:i386 libopenal-dev:i386 libjpeg-dev:i386 libpng-dev:i386 libcurl4-gnutls-dev:i386 libbz2-dev:i386 libedit-dev:i386` для 64-бит системы.

### Arch Linux

#### Необходимые зависимости

- Установите `git python gcc gcc-multilib sdl2 freetype2 fontconfig zlib bzip2 libjpeg libpng curl openal opus`.

## Windows

- Установите MSVC 15.9 и Windows SDK из Visual Studio Installer.
- Установите [Python 3](https://python.org/downloads) и добавьте в Path.
- Следуйте общим инструкциям по сборке ниже.

## Windows on ARM (WoA)

Этот форк поддерживает нативную компиляцию ARM64 для устройств Windows on ARM (например, Snapdragon X Elite).

### Предварительные требования

1. Установите Visual Studio 2022 с рабочей нагрузкой **Desktop development with C++**
2. Установите **инструменты сборки ARM64** (включены в рабочую нагрузку)
3. Установите Python 3.x

### Сборка

```batch
:: Откройте "Developer Command Prompt for VS 2022" (ARM64 Native)
:: Или запустите vcvarsall.bat arm64

cd path\to\source-engine
python waf configure -T release -d
python waf build
```

### Важные замечания

- Система сборки waf автоматически определяет нативную компиляцию ARM64
- Не нужны флаги кросс-компиляции при сборке на ARM64 оборудовании
- `d3dx9` автоматически пропускается на ARM64 (недоступен)
- Библиотеки должны быть в директории `lib/win32/arm64/`
- Для выделенного сервера: `python waf configure -T release -d --build-games=hl2mp`

### Структура библиотек

```
lib/
  win32/
    arm64/     ← Библиотеки ARM64 هنا
      SDL2.lib
      SDL2.dll
      libjpeg.lib
      libpng.lib
      libz.lib
    amd64/     ← Библиотеки x86_64
    x86/       ← Библиотеки x86
```

## OSX

### Подготовка

- Установите Xcode из AppStore.
- Установите инструменты сборки Xcode командой `xcode-select --install`.
- Установите [HomeBrew](https://brew.sh/).

### Необходимые зависимости

- Запустите `brew install sdl2 freetype2 fontconfig pkg-config opus libpng libedit`

## BSD

### FreeBSD

#### Необходимые зависимости

- Используйте `pkg ins python sdl2 freetype2 fontconfig curl pkgconf openal-soft jpeg-turbo png`.

## Общие инструкции по сборке

- Для использования системы сборки WAF необходимо установить python. Рекомендуется: Python 3.
- Запустите `./waf configure -T BUILDMODE`, где `BUILDMODE` — это `release` или `debug`.
- В Windows используйте `.\waf.bat` или запустите `python waf`.
- Если нужна 64-битная сборка, добавьте аргумент `-8` или `--64bits`.

### Выделенный сервер

- Добавьте опцию `-d`: `./waf configure -T release -d`

## Android (на Linux)

### Подготовка

- Скачайте Android NDK r10e
- Скачайте CLANG 11 или используйте системный clang
- Установите переменные окружения и добавьте аргументы WAF: `--togles --android=armeabi-v7a-hard,host,21`
- Для arm64: используйте `aarch64` и добавьте флаг `-8`
