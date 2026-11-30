<p align="center">
  <img src="docs/cover.jpg" alt="LEGO Pirates of the Caribbean for Nintendo Switch" width="70%">
</p>

<h1 align="center">LEGO Pirates of the Caribbean for Nintendo Switch</h1>

<p align="center">
  <strong>Рекомпиляция LEGO Pirates of the Caribbean с Xbox 360 для Nintendo Switch</strong>
</p>

<p align="center">
  <a href="https://github.com/derzhivkurse/lego-pirates-nx/releases"><img alt="Выпуски" src="https://img.shields.io/badge/Выпуски-E4BC71?style=for-the-badge"></a>
  <a href="https://t.me/derzhivkurse_games"><img alt="Поддержка в Telegram" src="https://img.shields.io/badge/Поддержка-229ED9?style=for-the-badge&amp;logo=telegram&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#о-порте">О порте</a> · <a href="#установка">Установка</a> · <a href="#поддержка">Поддержка</a>
</p>

## О порте

Код PowerPC из версии для Xbox 360 перекомпилирован для ARM64 и работает на Switch нативно. Порт выводит игру и интерфейс в 720p, использует обозначения кнопок Switch и включает русский язык по умолчанию. **LEGO Pirates installer** добавляет плитку игры в меню HOME. Автор сборки — **derzhivkurse**.

На Switch проверены запуск из HOME, создание и повторное открытие сохранения и прохождение первых сцен Порт-Ройяла. В тяжёлых сценах возможны просадки частоты кадров.

> [!IMPORTANT]
> Для запуска понадобятся файлы своего диска LEGO Pirates of the Caribbean для Xbox 360. Поддерживаемая версия имеет Title ID `42560802`, Media ID `24B81DD2` и версию `0.0.0.2`.

## Установка

Понадобится Switch с Atmosphère и Homebrew Menu. Для плитки в HOME нужен sys-patch. Подготовьте около 7 ГБ на microSD при копировании файлов с компьютера или около 14 ГБ при установке из ISO на этой же карте. После первого запуска игре потребуется место для кэша.

Пошаговая установка, дерево папок, обновление и поиск журналов описаны в [полной инструкции](INSTALL.md).

## Поддержка

По ошибкам и вопросам пишите в [Telegram](https://t.me/derzhivkurse_games). Укажите модель Switch, версию Atmosphère и шаги перед сбоем. Для установки приложите `installer.log`, для игры — свежий `lego_pirates_*.log`. [Где найти журналы](INSTALL.md#где-найти-журналы)
