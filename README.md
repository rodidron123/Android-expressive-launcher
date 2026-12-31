# Android Expressive Launcher

Веб-лаунчер в стиле Material 3 Expressive. Он показывает домашний экран и запускает Android через Wasmdroid в iframe; если встраивание ограничено браузером или сайтом, доступна кнопка открытия Wasmdroid в новой вкладке.

## Размещение на GitHub Pages

В репозитории открой **Settings → Pages**, в разделе **Build and deployment** выбери **GitHub Actions**. После этого workflow автоматически опубликует сайт при коммите в `main`.

## Запуск Android

Нажми «Запустить Android». Wasmdroid загружает системный образ в браузер и позволяет выбрать APK уже внутри Android. Эмуляция использует ресурсы устройства; поддержка приложений зависит от архитектуры APK и функций приложения.

Сайт не хранит APK на GitHub. Android runtime предоставляется Wasmdroid: https://wasmdroid.dev/

## Лицензии

Собственный HTML/CSS/JS этого репозитория распространяется под MIT (см. LICENSE). Android runtime и системный образ Wasmdroid загружаются с Wasmdroid и лицензируются отдельно: https://github.com/Aditya1404Sal/wasmdroid
