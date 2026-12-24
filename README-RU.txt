PITBIKE X — ГОТОВЫЙ ANDROID-ПРОЕКТ ДЛЯ СБОРКИ APK ЧЕРЕЗ GITHUB

ТЕБЕ НЕ НУЖНО СОЗДАВАТЬ ФАЙЛЫ ИЛИ ПРАВИТЬ КОД.

1. Создай ПУСТОЙ репозиторий на GitHub.
2. Распакуй этот ZIP на телефоне.
3. Загрузи ВСЁ СОДЕРЖИМОЕ папки PITBIKE-X-ANDROID в корень репозитория (не загружай саму внешнюю папку).
4. Открой вкладку Actions.
5. Выбери "Build PITBIKE X APK" и нажми "Run workflow".
   При push в main/master сборка также запускается автоматически.
6. Дождись зелёной галочки, открой завершённый запуск и скачай Artifact "PITBIKE-X-APK".
7. Внутри скачанного artifact ZIP будет app-debug.apk. Установи его на Android.

ТВОЁ ФОТО:
- public/pitbike-icon.png — иконка веб-версии.
- assets/icon.png и android-icons/res — иконка Android-приложения.

GitHub Actions собирает APK на серверах GitHub. На телефоне нужен только браузер и аккаунт GitHub.
Если сборка завершится ошибкой, открой Build PITBIKE X APK → соответствующий шаг → скопируй красный текст ошибки.
