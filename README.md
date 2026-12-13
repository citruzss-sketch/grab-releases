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

У каждой версии есть `SHA256SUMS.txt` с контрольными суммами. Для 1.0.0:

```
54404561c672d02e576fe74d684687836aeab194708b0e3ea3e83ec47f811342  grab-linux.AppImage
ea1ecaf7c6eaf4f7b4b9cd99107c2748b337e432f2df14eafc09289530e3fabd  grab-linux.deb
c62ab86001f9304fdcc8a83db49d5a7f598379daf98d27babb823673073bacb7  grab-linux.pacman
e66538a561e631d8d41041082dce9e2165de5a2663bafbd8ee153dc9039420f1  grab-mac-arm64.dmg
4a4630bcd8cc22ce2df7dd8fab25ce5a83337db9d04d6310188fa356c2be5149  grab-mac-x64.dmg
239f1648abd1503b6ee12f399feaabeca3f72e16959afe60f71e872ba5e42d3d  grab-windows-setup.exe
f7738bb34dae24786580d7883914ecfac73e31f6654bf475db1a8816a001c4e2  grab-windows-setup.exe.blockmap
```

Сравни со своим файлом:

- Mac / Linux: `shasum -a 256 grab-mac-arm64.dmg`
- Windows (PowerShell): `Get-FileHash grab-windows-setup.exe`
