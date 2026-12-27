<p align="center"><img src="assets/android/logo.png" width="680" alt="Project 2099 · Android Edition"></p>

# Android Beta 2 • Публичный тест

**[Скачать APK · Download for Android](https://github.com/GenryTheFox0/Project-2099/releases/download/android-v1.0.0-beta.2/Project2099-Android-Beta2.apk)** · [English](#english) · [Что изменилось](https://github.com/GenryTheFox0/Project-2099/releases/tag/android-v1.0.0-beta.2) · [SHA-256](https://github.com/GenryTheFox0/Project-2099/releases/download/android-v1.0.0-beta.2/SHA256SUMS.txt)

Теперь Spider-Man: Edge of Time можно поставить **целиком с телефона**. Тебе нужны APK и собственная копия игры для Xbox 360. Запускать Windows, Winlator и установщик для ПК не придётся.

## Поддержать Project 2099

**[Boosty](https://boosty.to/genrythefox) · [DonationAlerts](https://www.donationalerts.com/r/genrythefoxmax) · [DonatePay](https://donatepay.ru/don/1411886) · [Patreon](https://www.patreon.com/cw/GenryTheFox)**

Игра и обновления порта бесплатны. Ссылки открывают выбранный сервис. В лаунчере те же четыре кнопки на главном экране.

![Главная страница на POCO X7 Pro](assets/android/beta2/launcher.png)

*На снимке тестовый профиль. В APK нет чужих сохранений и открытых достижений.*

## Как установить

1. Установи [**Project2099-Android-Beta2.apk**](https://github.com/GenryTheFox0/Project-2099/releases/download/android-v1.0.0-beta.2/Project2099-Android-Beta2.apk). На телефоне появится **P2099 Beta 2**.
2. Нажми **«Установить игру»**. Если одна версия уже есть, пункт установки доступен в разделе «О порте».
3. Выбери **«Русское»** или **«Оригинал»** для импорта диска. Для готовой установки с ПК приложение определит издание по папке.
4. Выбери источник по таблице ниже. Оставь приложение открытым, пока оно проверяет и собирает данные. Обрати внимание на свободное место перед установкой.
5. Нажми **«Играть»**. При первом запуске подготовка графики может занять время.

| Что у тебя есть | Куда нажать |
| --- | --- |
| ISO или XISO Xbox 360 | «Файл» → выбери образ |
| ZIP с одной игрой или одним ISO | «Файл» → выбери ZIP. Потребуется дополнительное место для распаковки |
| Распакованная игра | «Папка» → выбери каталог с `Default.xex` и `Data` |
| Games on Demand, он же GoD | «Папка» → выбери папку с `00007000` или папку, где файл контейнера лежит рядом с одноимённой папкой `.data` |
| Уже установленная ПК Beta 5 | «Папка» → выбери папку, где лежат `Data` и `Mods`. Можно выбрать и отдельное издание |
| Архив 7z или RAR | Сначала распакуй на телефоне. Затем выбери получившийся ISO или папку |
| Только `Setup.exe`, `Payload.zip` или `Default.xexp` | Нужна собственная копия игры. Это установочные файлы и обновления |

Используй отдельную папку внутри «Загрузок», если Android не разрешает выбрать сам каталог «Загрузки». Разреши доступ именно к игровой папке. Открывать скрытый каталог Android/data через файловый менеджер не требуется.

## Что нужно и что сохраняется

- **Android 11 или новее**, ARM64 и подходящий драйвер Vulkan 1.3. Рекомендуется 8 ГБ оперативной памяти. Работа на всех моделях телефонов не проверена.
- APK весит около **922 МБ**. Для одного издания оставь дополнительно хотя бы **8 ГБ** сверх исходной копии и места под APK. Для ZIP с образом понадобится место и под временные файлы. Установка обоих изданий занимает больше.
- Beta 2 ставится **рядом с Beta 1**. У приложений разные папки. Прогресс автоматически между ними не копируется. Оставь старую версию и данные на месте до проверки новой.
- Костюм «Нет пути домой» входит в набор при установке из образа. В готовой установке с ПК перенеси также `Mods`, если хочешь сохранить свои модификации.
- Для графики начни с **«Авто» и 30 кадров/с**. Если устройство греется, попробуй 540p и экономию батареи. При белом экране или артефактах попробуй безопасный режим и перезапусти игру.

## Результаты теста и известные проблемы

На POCO X7 Pro с Mali-G720 проверили запуск русской версии, контроллер на экране и бой. На коротком участке боя при 540p и лимите 30 экран показывал около 30 кадров/с. Переходы между сценами могут сопровождаться рывками. На старте замечена краткая Т-поза.

На том же телефоне запустили установочный код APK с исходным GoD из 33 частей. Подготовка оригинального издания заняла **109 секунд**, все **322 файла** совпали с ПК. Это проверка сборки данных на телефоне. Все варианты системного диалога выбора папки на устройствах разных производителей ещё предстоит проверить.

Добавлены исправления форматов моделей для Adreno и обработки пересвета для белых сцен. Физических тестов на Snapdragon 4 Gen 1, Adreno 830/840 и Exynos 2600 пока нет. Если тестируешь, напиши модель, версию Android, издание, настройки и место ошибки. Скриншот очень поможет. Сохранения и игровые архивы отправлять не нужно.

[Сообщить об ошибке](https://github.com/GenryTheFox0/Project-2099/issues/new) · [Discord](https://discord.gg/2Yy45gJap3) · [Telegram](https://t.me/teamgenrythefox)

## English

**[Download the Android Beta 2 APK](https://github.com/GenryTheFox0/Project-2099/releases/download/android-v1.0.0-beta.2/Project2099-Android-Beta2.apk)** · [All changes](https://github.com/GenryTheFox0/Project-2099/releases/tag/android-v1.0.0-beta.2) · [SHA-256](https://github.com/GenryTheFox0/Project-2099/releases/download/android-v1.0.0-beta.2/SHA256SUMS.txt)

Install **Spider-Man: Edge of Time** on your phone with the APK and your own supported Xbox 360 game. The conversion tools run on Android. You can leave the Windows installer and Winlator out of the process.

![A gameplay test on POCO X7 Pro](assets/android/beta2/gameplay.png)

### Installation

1. Install the APK and open **P2099 Beta 2**. It installs alongside Beta 1 with separate storage. Keep your older app and its saves. Progress does not transfer automatically.
2. Tap **Install the game**. If an edition is already there, use the installation option under About.
3. Pick **Original** or **Russian** for a fresh Xbox 360 import. A prepared PC folder keeps its own edition.
4. Select **File** for ISO, XISO or a ZIP containing one game or one image. Extract 7z and RAR archives first.
5. Select **Folder** for an extracted game containing `Default.xex` and `Data`, the parent of a GoD container and its `.data` directory, or the PC Beta 5 folder containing `Data` and `Mods`.
6. Keep the app open during preparation. Tap **Play** when ready. First-time shader work may take a little longer.

If the Android file picker blocks the Downloads root, use a subfolder inside Downloads. You do not need access to the hidden Android/data folder. An installer, payload or title update on its own cannot supply the game.

### What to expect

- Android 11+, ARM64 and a compatible Vulkan 1.3 driver. We recommend 8 GB RAM. Allow at least 8 GB free for one edition besides the source and APK. A ZIP needs more space to unpack.
- The APK is about 922 MB. Both editions can live on the same device. The prepared PC import can retain your existing mod choices.
- Start with **Auto** and 30 FPS. Try 540p and Battery saver to reduce load. If the scene is white, try Safe Render and restart the game.
- The POCO X7 Pro test covered Russian gameplay and on-screen controls. Short combat samples at 540p were around 30 FPS with a 30 FPS cap. A 33-part GoD conversion on the phone took 109 seconds. All 322 original-edition files matched the PC reference.
- Known issues include a brief T-pose on startup and hitches during transitions. The Adreno fixes still need device tests. The Android file picker can vary by manufacturer.
- Please include device, GPU, Android version, edition, location and settings in a [bug report](https://github.com/GenryTheFox0/Project-2099/issues/new). Screenshots are welcome. Keep saves and game data private.

### Support Project 2099

**[Boosty](https://boosty.to/genrythefox) · [DonationAlerts](https://www.donationalerts.com/r/genrythefoxmax) · [DonatePay](https://donatepay.ru/don/1411886) · [Patreon](https://www.patreon.com/cw/GenryTheFox)**

The port and updates are free. Donations are optional and unlock no extra features.

**Credits** · Project 2099 and Android port by **GenryTheFox**. Based on [EdgeOfTimeRecomp](https://github.com/goliathret/EdgeOfTimeRecomp) by Graine25, with ReXGlue, SDL, PKZLib and zlib. [Component notices](licenses/android). Unofficial fan project. The original game belongs to Activision and Marvel.
