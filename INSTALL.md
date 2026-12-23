# How to install Serious Andreas

[English](#english) | [Русский](#русский)

## English

### WHAT YOU NEED
- **GRAND THEFT AUTO: SAN ANDREAS FOR PC, VERSION 1.0 US OR 1.01 EU.** The Steam / Rockstar Launcher versions (2.0 and
  later) and the Definitive Edition do not work.
- **SERIOUS SAM 2**, installed.
- **WINDOWS 10 OR 11.**

### DOWNLOAD
[Open the release page](https://github.com/gamefusion23/serious-andreas/releases/latest) and take
`Serious-Andreas-0.16.0.zip` under **Assets** at the bottom. Do not take "Source code": the mod is not in it.

### INSTALL
1. Copy your saves first: `Documents\GTA San Andreas User Files`.
2. Right-click the ZIP, choose **Extract All**, and unpack it into a folder of its own, for example
   `Documents\Serious Andreas`. Do not start the mod from inside the ZIP. You do not need to copy anything into the game
   folders.
3. Start `SeriousAndreas.exe`. Always start the game with this file.
4. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**: the file is new and not
   signed.
5. The mod looks for your games by itself. If it asks for a folder, choose:
   - San Andreas: the folder with `gta_sa.exe`;
   - Serious Sam 2: the folder with the `Bin` folder and the `.gro` files.
6. Start a new game or load your save.
7. On foot, press `]`. Press it again to go back to San Andreas.

### IF IT DOES NOT WORK
| Problem | What to do |
|---|---|
| "This gta_sa.exe is not supported" | Your San Andreas is another version. You need 1.0 US or 1.01 EU. |
| The antivirus removed the exe or the dll | The mod loads a DLL into the game, and some antivirus programs warn about that. Compare the ZIP with the SHA-256 sum on the release page, then restore the file. |
| A game was moved to another folder | Delete `%LOCALAPPDATA%\SeriousAndreas\launcher.ini` and start the mod again. |
| The key does nothing | Be on foot, not in a vehicle, and check that you started the game with `SeriousAndreas.exe`. |
| The game crashes | Try without other mods (CLEO, Mod Loader, ENB, widescreen plugins). |

Still broken? [Report it here](https://github.com/gamefusion23/serious-andreas/issues/new?template=bug_report.yml) and
attach `%LOCALAPPDATA%\SeriousAndreas\seriousandreas.log`. The log can show your Windows user name: blank it out first.

### UNINSTALL
Delete the mod's folder and `%LOCALAPPDATA%\SeriousAndreas`. The game folders were not changed.

## Русский

### ЧТО НУЖНО
- **GRAND THEFT AUTO: SAN ANDREAS ДЛЯ ПК, ВЕРСИЯ 1.0 US ИЛИ 1.01 EU.** Версии из Steam и Rockstar Launcher (2.0 и новее)
  и Definitive Edition не подходят.
- **SERIOUS SAM 2**, установленная.
- **WINDOWS 10 ИЛИ 11.**

### СКАЧАТЬ
[Откройте страницу релиза](https://github.com/gamefusion23/serious-andreas/releases/latest) и скачайте
`Serious-Andreas-0.16.0.zip` внизу, в разделе **Assets**. «Source code» не скачивайте: мода там нет.

### УСТАНОВКА
1. Сначала скопируйте свои сохранения: `Документы\GTA San Andreas User Files`.
2. Нажмите на ZIP правой кнопкой, выберите **«Извлечь все»** и распакуйте в отдельную папку, например
   `Документы\Serious Andreas`. Не запускайте мод прямо из архива. В папки игр ничего копировать не нужно.
3. Запустите `SeriousAndreas.exe`. Всегда запускайте игру этим файлом.
4. Если появилось окно «Система Windows защитила ваш компьютер», нажмите **«Подробнее»**, затем **«Выполнить в любом
   случае»**: файл новый и без цифровой подписи.
5. Мод сам ищет игры. Если он попросит папку, выберите:
   - San Andreas: папку, где лежит `gta_sa.exe`;
   - Serious Sam 2: папку, где лежат папка `Bin` и файлы `.gro`.
6. Начните новую игру или загрузите сохранение.
7. Когда персонаж стоит на ногах, нажмите `Ъ` (`]`). Та же клавиша ещё раз вернёт обычную San Andreas.

### ЕСЛИ НЕ РАБОТАЕТ
| Проблема | Что делать |
|---|---|
| "This gta_sa.exe is not supported" | У вас другая версия San Andreas. Нужна 1.0 US или 1.01 EU. |
| Антивирус удалил exe или dll | Мод загружает DLL в игру, и некоторые антивирусы на это ругаются. Сверьте ZIP с суммой SHA-256 на странице релиза и восстановите файл. |
| Игра переехала в другую папку | Удалите `%LOCALAPPDATA%\SeriousAndreas\launcher.ini` и запустите мод снова. |
| Клавиша не действует | Выйдите из машины и проверьте, что игра запущена через `SeriousAndreas.exe`. |
| Игра вылетает | Попробуйте без других модов (CLEO, Mod Loader, ENB, широкоэкранные плагины). |

Не помогло? [Напишите сюда](https://github.com/gamefusion23/serious-andreas/issues/new?template=bug_report.yml) и
приложите `%LOCALAPPDATA%\SeriousAndreas\seriousandreas.log`. В логе может быть имя вашего пользователя Windows: сотрите
его перед отправкой.

### УДАЛЕНИЕ
Удалите папку мода и `%LOCALAPPDATA%\SeriousAndreas`. Папки игр мод не менял.
