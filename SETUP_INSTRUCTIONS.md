# Инструкция по настройке проекта "Минутка психологии PRO"

## 📋 Предварительные требования

### 1. Установка Flutter SDK
**📖 Подробная инструкция:** [FLUTTER_SETUP.md](FLUTTER_SETUP.md)

**Быстрая установка:**
```powershell
# Установка через winget (рекомендуется)
winget install Google.Flutter

# Или установка Android Studio
winget install Google.AndroidStudio

# Проверка установки
flutter doctor
```

**Альтернативные способы:**
- Скачайте с официального сайта: https://flutter.dev/docs/get-started/install
- Установите через Chocolatey: `choco install flutter`

### 2. Установка Android Studio
1. Скачайте Android Studio: https://developer.android.com/studio
2. Установите Android SDK
3. Настройте эмулятор Android или подключите физическое устройство

## 🚀 Запуск проекта

### 1. Установка зависимостей
```bash
cd C:\minutka_psychology_pro
flutter pub get
```

### 2. Проверка конфигурации
```bash
flutter doctor
```

### 3. Запуск приложения
```bash
# Для эмулятора/устройства
flutter run

# Для веб-версии (если нужно)
flutter run -d chrome
```

## 🔧 Решение возможных проблем

### Проблема: Flutter не найден
**Решение:** Убедитесь, что Flutter добавлен в PATH и перезапустите терминал.

### Проблема: Android SDK не найден
**Решение:** 
1. Установите Android Studio
2. Запустите `flutter doctor --android-licenses`
3. Примите все лицензии

### Проблема: Ошибки компиляции
**Решение:**
1. Выполните `flutter clean`
2. Выполните `flutter pub get`
3. Перезапустите приложение

## 📱 Сборка APK

### 1. Debug APK
```bash
flutter build apk --debug
```

### 2. Release APK
```bash
flutter build apk --release
```

### 3. App Bundle (для Google Play)
```bash
flutter build appbundle --release
```

## 📁 Структура проекта

```
minutka_psychology_pro/
├── lib/
│   ├── main.dart                 # Точка входа
│   ├── models/                   # Модели данных
│   ├── screens/                  # Экраны приложения
│   ├── services/                 # Сервисы (БД, пользователи)
│   └── widgets/                  # Кастомные виджеты
├── assets/                       # Ресурсы
│   ├── images/                   # Изображения
│   ├── animations/               # Lottie анимации
│   ├── icons/                    # Иконки
│   └── fonts/                    # Шрифты
├── android/                      # Android конфигурация
└── pubspec.yaml                  # Зависимости
```

## 🎯 Основные функции приложения

1. **Тест темперамента** - 8 вопросов для определения психотипа
2. **Зеркало эмоций** - быстрый выбор настроения
3. **Дневник эмоций** - визуальный дневник без слов
4. **Челленджи** - программы на 7-30 дней
5. **Микро-образование** - карточки с фактами о психологии
6. **Аватар-наставник** - визуальный помощник
7. **Локальное хранение** - все данные хранятся на устройстве

## 🔒 Безопасность

- Все данные хранятся локально в SQLite
- Поддержка PIN-кода и биометрии
- Никаких внешних подключений

## 📞 Поддержка

При возникновении проблем:
1. Проверьте `flutter doctor`
2. Убедитесь, что все зависимости установлены
3. Проверьте логи в консоли
