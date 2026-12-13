# grab. для компьютера

grab. — музыкальный плеер из Телеграма, теперь отдельным приложением на Mac, Windows и Linux.

Здесь лежат только установщики. Приложение — это окно с плеером [grabdot.app](https://grabdot.app): внутри нет ничего, кроме окна, иконки в трее, медиаклавиш и обновлений. Всё остальное работает на сайте, поэтому новые функции появляются в приложении сразу.

## Скачать

| Система | Файл |
|---|---|
| Mac на Apple Silicon (M1–M5) | [grab-mac-arm64.dmg](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-mac-arm64.dmg) |
| Mac на Intel | [grab-mac-x64.dmg](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-mac-x64.dmg) |
| Windows 10 / 11 | [grab-windows-setup.exe](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-windows-setup.exe) |
| Linux (любой) | [grab-linux.AppImage](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-linux.AppImage) |
| Ubuntu, Debian | [grab-linux.deb](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-linux.deb) |
| Arch | [grab-linux.pacman](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-linux.pacman) |

Все версии — во вкладке [Releases](https://github.com/citruzss-sketch/grab-releases/releases).

## Первый запуск

У grab. пока нет платной подписи Apple и Microsoft, поэтому система один раз переспросит.

- **Mac.** Перетащи grab. в папку «Программы» и открой. Если macOS не даёт открыть: «Системные настройки» → «Конфиденциальность и безопасность» → внизу «Всё равно открыть».
- **Windows.** Если появилось синее окно «Windows защитила ваш компьютер»: «Подробнее» → «Выполнить в любом случае».
- **Linux (AppImage).** Сделай файл исполняемым (`chmod +x grab-linux.AppImage`) и запусти.

## Обновления

- Windows и AppImage обновляются сами: новая версия скачивается тихо и ставится, когда выходишь из grab.
- Mac, .deb и .pacman: grab. сам скажет, что вышла новая версия, и откроет её скачивание. Ставится поверх старой, вход и настройки остаются.

## Проверить файл

У каждой версии есть `SHA256SUMS.txt` с контрольными суммами. Сравни со своим файлом:

- Mac / Linux: `shasum -a 256 grab-mac-arm64.dmg`
- Windows (PowerShell): `Get-FileHash grab-windows-setup.exe`
