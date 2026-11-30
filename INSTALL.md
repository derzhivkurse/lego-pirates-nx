# Установка LEGO Pirates of the Caribbean на Nintendo Switch

[Скачать ZIP для microSD](https://github.com/derzhivkurse/lego-pirates-nx/releases/download/installer/lego-pirates-nx-sd.zip) · [Страница выпуска](https://github.com/derzhivkurse/lego-pirates-nx/releases/tag/installer) · [Поддержка в Telegram](https://t.me/derzhivkurse_games)

## Что понадобится

- Nintendo Switch с Atmosphère и Homebrew Menu. Для плитки в HOME нужен sys-patch.
- Свой диск LEGO Pirates of the Caribbean для Xbox 360 или его ISO. Title ID `42560802`, Media ID `24B81DD2`, версия `0.0.0.2`.
- Около 7 ГБ на microSD при копировании распакованных файлов или около 14 ГБ при импорте ISO с той же карты. Оставьте запас для кэша, который игра сохранит после первого запуска.

## Установка с файлами своего диска

1. Распакуйте ZIP выпуска в корень microSD. Папка `switch` из архива должна оказаться в корне карты.
2. Извлеките файлы своего диска на компьютере и скопируйте в `/switch/lego-pirates-nx/game_root/` семь файлов из дерева ниже.
3. Откройте **LEGO Pirates installer** в Homebrew Menu в режиме приложения. При запуске через title override удерживайте **R** на установленной игре до открытия Homebrew Menu.
4. Нажмите **A** и дождитесь `Ready`. Запустите **LEGO Pirates of the Caribbean** из HOME.

Основные файлы на карте перед запуском установщика

```text
sdmc:/
└── switch/
    ├── pirates-installer/
    │   └── pirates-installer.nro
    └── lego-pirates-nx/
        ├── lego-pirates-nx.nro
        ├── lego_pirates.toml
        └── game_root/
            ├── Default.xex
            ├── GAME.DAT
            ├── GAME0.DAT
            ├── GAME1.DAT
            ├── GAME2.DAT
            ├── GAME3.DAT
            └── GAME4.DAT
```

## Установка из ISO на microSD

1. Распакуйте ZIP в корень карты. Удалите `PUT_THE_DISC_FILES_HERE.txt` из `/switch/lego-pirates-nx/game_root/`. Для импорта образа папка должна быть пустой.
2. Скопируйте образ своего диска в корень карты или в `/switch/pirates-installer/`. Для FAT32 разделите образ на части по 2 ГБ с именами `Pirates.iso.00`, `Pirates.iso.01` и далее без пропусков.
3. Откройте **LEGO Pirates installer** в режиме приложения и нажмите **A**. После `Ready` запустите игру из HOME. После проверки запуска копию ISO можно убрать с microSD.

## Первый запуск

При первом запуске дождитесь компиляции шейдеров на экране с обложкой. На проверенной Switch подготовка заняла около трёх минут. Кэш сохраняется на microSD для следующего запуска.

## Повтор, обновление и удаление

- После прерванного импорта снова нажмите **A**.
- Для обновления плитки в HOME нажмите **X**, затем **Y** и затем **A**.
- При обновлении закройте игру. Сохраните папки `game_root` и `userdata` и копию своего `lego_pirates.toml`, если меняли настройки.
- **X**, затем **Y** удаляет только плитку. **X**, затем **A** также удаляет файлы диска, которыми управляет установщик. Сохранения и настройки остаются в папке игры.

## Где найти журналы

- Установщик — `/switch/lego-pirates-nx/installer.log`.
- Игра — свежий файл `lego_pirates_*.log` в `/switch/lego-pirates-nx/logs/`.
- Сбой Atmosphère — код ошибки или соответствующий файл из `/atmosphere/crash_reports/`.

[Написать в Telegram](https://t.me/derzhivkurse_games)
