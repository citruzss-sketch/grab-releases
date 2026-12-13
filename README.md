<p align="center">
  <img src="assets/banner.jpg" alt="grab. для компьютера: Mac, Windows и Linux" width="100%">
</p>

<h3 align="center">grab. — музыкальный плеер из Телеграма, своим окном на компьютере</h3>

<p align="center">
  <a href="https://grabdot.app"><b>grabdot.app</b></a> ·
  <a href="https://t.me/CitruzssTikTokBot?startapp">открыть в Телеграме</a> ·
  <a href="https://t.me/grabplayer">канал с обновлениями</a>
</p>

<br>

## Скачать

| Система | Файл |
|---|---|
| **Mac** на Apple Silicon (M1 и новее) | [grab-mac-arm64.dmg](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-mac-arm64.dmg) |
| **Mac** на Intel | [grab-mac-x64.dmg](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-mac-x64.dmg) |
| **Windows** 10 и 11 | [grab-windows-setup.exe](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-windows-setup.exe) |
| **Linux**, любой | [grab-linux.AppImage](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-linux.AppImage) |
| **Ubuntu, Debian** | [grab-linux.deb](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-linux.deb) |
| **Arch** | [grab-linux.pacman](https://github.com/citruzss-sketch/grab-releases/releases/latest/download/grab-linux.pacman) |

Короткий адрес для своей системы: **grabdot.app/download**. Все версии лежат во вкладке [Releases](https://github.com/citruzss-sketch/grab-releases/releases).

## Что умеет приложение

- **Своё окно и иконка** в Dock или на панели задач, клавиши музыки на клавиатуре, трек в «сейчас играет» системы.
- **Закрыл окно, музыка играет дальше.** grab. уходит в трей (на Mac в Dock), оттуда пауза и переключение треков.
- **Мини-плеер.** Узкое окно становится колонкой иконок, совсем маленькое превращается в мини-плеер.
- **Масштаб от 70 до 130 %**, клавишами ⌘ − / ⌘ + (Ctrl на Windows и Linux).
- **Запуск вместе с компьютером** на Windows и Linux: включается в трее.
- **Обновляется само.** Новые функции плеера появляются сразу, без новой версии приложения.

Вход тот же, что в Телеграме: наводишь камеру телефона на QR-код в окне grab. и жмёшь «Войти». Медиатека, плейлисты и друзья уже на месте.

## Первый запуск

У grab. пока нет платной подписи Apple и Microsoft, поэтому система один раз переспросит.

- **Mac.** Перетащи grab. в «Программы» и открой. Если macOS пишет, что не может проверить программу: «Системные настройки» → «Конфиденциальность и безопасность» → внизу «Всё равно открыть».
- **Windows.** Если появилось синее окно «Windows защитила ваш компьютер»: «Подробнее» → «Выполнить в любом случае».
- **Linux (AppImage).** Сделай файл исполняемым (`chmod +x grab-linux.AppImage`) и запусти.

## Обновления

- **Windows и AppImage** обновляются сами: новая версия скачивается тихо и ставится, когда выходишь из grab.
- **Mac, .deb и .pacman:** grab. сам скажет, что вышла новая версия, и откроет её скачивание. Ставится поверх старой, вход и настройки остаются.

## Проверить файл

У каждой версии есть `SHA256SUMS.txt` с контрольными суммами. Сравни со своим файлом:

- Mac и Linux: `shasum -a 256 grab-mac-arm64.dmg`
- Windows (PowerShell): `Get-FileHash grab-windows-setup.exe`

<br>

<p align="center"><sub>Здесь лежат только установщики. Сам плеер живёт на grabdot.app, поэтому приложение всегда показывает его последнюю версию.</sub></p>
