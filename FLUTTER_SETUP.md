# 🚀 Установка Flutter SDK для Windows

## 📋 Предварительные требования

1. **Windows 10/11** (64-bit)
2. **Git** (уже установлен)
3. **Visual Studio** или **Visual Studio Build Tools** (для компиляции)
4. **Android Studio** (для разработки Android приложений)

## 🔧 Установка Flutter SDK

### Способ 1: Через winget (рекомендуется)

```powershell
# Установка Flutter через winget
winget install --id=Google.Flutter

# Проверка установки
flutter --version
flutter doctor
```

### Способ 2: Ручная установка

1. **Скачайте Flutter SDK:**
   - Перейдите на https://flutter.dev/docs/get-started/install/windows
   - Скачайте последнюю стабильную версию

2. **Распакуйте архив:**
   ```powershell
   # Создайте папку для Flutter
   mkdir C:\flutter
   
   # Распакуйте архив в C:\flutter\
   # (используйте 7-Zip или встроенный архиватор)
   ```

3. **Добавьте в PATH:**
   ```powershell
   # Добавьте C:\flutter\bin в переменную PATH
   # Через системные настройки или PowerShell:
   $env:PATH += ";C:\flutter\bin"
   ```

### Способ 3: Через Chocolatey

```powershell
# Установка Chocolatey (если не установлен)
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Установка Flutter
choco install flutter
```

## 🛠 Установка дополнительных инструментов

### Android Studio

1. **Скачайте Android Studio:**
   - https://developer.android.com/studio

2. **Установите Android SDK:**
   - Откройте Android Studio
   - Перейдите в File → Settings → Appearance & Behavior → System Settings → Android SDK
   - Установите Android SDK Platform 33+ и Android SDK Build-Tools

3. **Настройте переменные среды:**
   ```powershell
   # Добавьте в переменные среды:
   ANDROID_HOME = C:\Users\%USERNAME%\AppData\Local\Android\Sdk
   # Добавьте в PATH:
   %ANDROID_HOME%\platform-tools
   %ANDROID_HOME%\tools
   ```

### Visual Studio Build Tools

```powershell
# Установка через winget
winget install Microsoft.VisualStudio.2022.BuildTools

# Или скачайте с официального сайта:
# https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022
```

## ✅ Проверка установки

```powershell
# Проверка Flutter
flutter doctor

# Ожидаемый вывод:
# [✓] Flutter (Channel stable, 3.x.x, on Microsoft Windows...)
# [✓] Windows Version (Installed version of Windows is version 10 or higher)
# [✓] Android toolchain - develop for Android devices
# [✓] Visual Studio - develop for Windows
# [✓] Android Studio (version 2023.x)
# [✓] VS Code (version 1.x.x)
```

## 🚨 Решение проблем

### Проблема: "flutter не является внутренней или внешней командой"

**Решение:**
```powershell
# Перезапустите терминал или обновите PATH
$env:PATH = [System.Environment]::GetEnvironmentVariable("PATH","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("PATH","User")
```

### Проблема: "Android SDK не найден"

**Решение:**
1. Установите Android Studio
2. Настройте ANDROID_HOME
3. Запустите `flutter doctor --android-licenses`

### Проблема: "Visual Studio не найден"

**Решение:**
```powershell
# Установите Visual Studio Build Tools
winget install Microsoft.VisualStudio.2022.BuildTools

# Или установите полную версию Visual Studio
winget install Microsoft.VisualStudio.2022.Community
```

## 🎯 Быстрая установка (все в одном)

```powershell
# Установка всех необходимых компонентов
winget install Google.Flutter
winget install Google.AndroidStudio
winget install Microsoft.VisualStudio.2022.BuildTools

# Проверка установки
flutter doctor
```

## 📱 Настройка эмулятора Android

1. **Откройте Android Studio**
2. **Создайте виртуальное устройство:**
   - Tools → AVD Manager
   - Create Virtual Device
   - Выберите Pixel 6 или другую модель
   - Скачайте и установите Android 13+ (API 33+)

3. **Запустите эмулятор:**
   ```powershell
   # Запуск эмулятора
   flutter emulators --launch <emulator_id>
   
   # Или через Android Studio
   ```

## 🔄 Обновление Flutter

```powershell
# Обновление Flutter
flutter upgrade

# Обновление зависимостей проекта
flutter pub upgrade
```

## 📚 Полезные команды

```powershell
# Проверка версии
flutter --version

# Проверка конфигурации
flutter doctor -v

# Очистка кэша
flutter clean

# Установка зависимостей
flutter pub get

# Запуск приложения
flutter run

# Сборка APK
flutter build apk --release
```

## 🆘 Если ничего не работает

1. **Перезагрузите компьютер** после установки
2. **Проверьте переменные среды** в системных настройках
3. **Запустите PowerShell от имени администратора**
4. **Проверьте антивирус** - он может блокировать загрузки

---

**После успешной установки переходите к [SETUP_INSTRUCTIONS.md](SETUP_INSTRUCTIONS.md) для настройки проекта!** 🚀
