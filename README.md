# t.fy — скачать / download

**RU** · [English below](#english)

t.fy — набор для чата Twitch: клиент для ПК, приложение для Android, расширение для браузера и чат для OBS.
Здесь лежат **только готовые программы**. Скачивать их нужно со страницы
**[Releases](https://github.com/torryfy/tfy-download/releases/latest)**.

| Файл | Что это |
|---|---|
| `tfy-setup.exe` | **Установщик** клиента t.fy для Windows 10/11 (64-бит), обновляется сам |
| `tfy-windows-x64.zip` | Тот же клиент без установки (портативный, без автообновления) |
| [`tfy-android.apk`](https://github.com/torryfy/tfy-download/releases/tag/android-v0.4.4) | Приложение для телефонов и планшетов Android 8.0 и новее (отдельная страница) |
| `tfy-extension-chromium.zip` | Расширение для Chrome, Opera, Edge, Brave, Яндекс Браузера |
| `tfy-overlay.zip` | Прозрачный чат для OBS (Browser Source) |
| `SHA256SUMS.txt` | Контрольные суммы файлов |

## Что умеет

- **Баллы t.fy.** Баллы копятся за просмотр стрима, их можно потратить на ★ у ника,
  **переливающийся ник** или **выделенное сообщение** (большой карточкой, в том числе на экране стрима).
- **Свой стиль ника:** 7 готовых наборов (Радуга, Неон, Огонь, Лёд, Золото, Сакура, Кислота) или свои 2–4 цвета,
  4 анимации и 6 шрифтов. Ник выглядит одинаково в клиенте, в браузере (и с 7TV) и в OBS.
- **Клиент для ПК:** темы, русский интерфейс, растягиваемая карточка профиля со стажем подписки,
  базой известных ботов и историей банов, карточки донатов DonationAlerts и DonatePay.
- **Дропсы Twitch:** t.fy находит стримы, где за просмотр дают награды по играм из твоего Steam, и показывает минуты.
  Список есть в программе, автопросмотр в расширении и в приложении для Android.
- **Приложение для Android:** стримы и чат, дропсы по играм из твоей библиотеки Steam, баллы, уведомления о стримах.
- **Чат для OBS:** прозрачный, смайлы 7TV / BTTV / FFZ, звёздочки, стили ников и покупки за баллы.

## Установка

### Клиент t.fy (Windows)
1. Скачай `tfy-setup.exe` и запусти. Права администратора не нужны.
2. Если Windows покажет синее окно «Windows защитила ваш компьютер», нажми
   **Подробнее → Выполнить в любом случае**. Это обычное окно для программ без платной подписи кода.
3. Следуй установщику, t.fy запустится сам.
4. Войди через Twitch: нажми «Войти», войди на странице Twitch, нажми **Скопировать**,
   потом в t.fy — **Вставить данные входа**.
5. Для баллов и покупок нужен **ключ t.fy**: его выдаёт стример. Вставь ключ в настройках t.fy
   (вкладка t.fy) или в окошке расширения. Ключ привязывается к твоему аккаунту Twitch.

**Обновления приходят сами:** t.fy проверяет новые версии и предлагает установить (или меню ◆ →
«Проверить обновления»). Файл проверяется по контрольной сумме, настройки и вход сохраняются.

Без установки: распакуй `tfy-windows-x64.zip` в любую папку и запусти `t.fy.exe`
(обновлять такую копию нужно вручную).

**Не открывается сервер (у некоторых провайдеров, например МТС)?** t.fy и расширение сами пробуют
запасные адреса. Если не помогло — напиши, это поможет добавить новый.

### Приложение для Android
1. На телефоне открой [страницу приложения](https://github.com/torryfy/tfy-download/releases/tag/android-v0.4.4) и скачай `tfy-android.apk`.
2. Открой файл. Телефон попросит разрешить браузеру установку приложений: разреши и нажми **Установить**.
3. Войди через Twitch. Для баллов и дропсов введи ключ t.fy в профиле, он тот же, что на ПК.
   Нет ключа? Нажми «Получить ключ t.fy»: приложение откроет канал автора, напиши ему в чат на стриме.

**Дропсы.** Во вкладке «Дропсы»:
- **Подключить Steam:** войди на странице Steam, и игры из библиотеки, по которым сейчас идут дропсы, сами появятся в списке.
  Приложение берёт только список игр и сразу стирает вход в Steam с телефона. Другие игры добавляются кнопкой «+».
- **Автопросмотр:** t.fy сам открывает стрим, где награду дают за минуты, и показывает, сколько засчитано.
  «Открыть чат стрима» покажет чат под видео.
- **С выключенным экраном:** по умолчанию выключено. Twitch не одобряет просмотр без зрителя и может не засчитать минуты
  или наказать аккаунт, поэтому включай на свою ответственность.
- **Награды** забираешь ты сам в инвентаре Twitch. Чтобы они пришли, привяжи аккаунт игры к Twitch.

Когда выйдет новая версия, приложение скажет об этом в профиле. Она ставится поверх, вход и настройки сохраняются.

### Расширение для браузера
Расширения пока нет в магазине Chrome, поэтому оно ставится вручную:
1. Скачай `tfy-extension-chromium.zip` и **распакуй** в папку, которую не будешь удалять.
2. Открой страницу расширений: `chrome://extensions` (Opera: `opera://extensions`, Edge: `edge://extensions`).
3. Включи **Режим разработчика** (переключатель справа вверху).
4. Нажми **Загрузить распакованное** и выбери распакованную папку (ту, где лежит `manifest.json`).
5. Закрепи значок t.fy на панели браузера и открой чат Twitch.

Обновление: распакуй новую версию в ту же папку и нажми ⟳ на карточке t.fy в списке расширений.

### Дропсы на компьютере
- **В программе:** меню ◆ → «Дропсы Twitch». Игры берутся из Steam на этом компьютере, входить никуда не нужно.
- **Автопросмотр в расширении:** значок t.fy → «Дропсы» → «Подключить Steam» или добавь игры сам, потом «Включить».
  Нужен ключ t.fy. Нет ключа? Нажми «Получить ключ t.fy» и напиши автору в чат на стриме.
- Награды забираешь ты сам в инвентаре Twitch. Чтобы они пришли, привяжи аккаунт игры к Twitch.
- Twitch может не одобрять автоматический просмотр, включай на свою ответственность.

### Чат для OBS
1. Скачай `tfy-overlay.zip` и распакуй, например в `C:\tfy-overlay`.
2. Открой `config.html` в браузере, укажи свой канал и нажми **Скачать config.js**.
   Положи файл в ту же папку.
3. В OBS: **Источники → + → Браузер**, отметь **Локальный файл** и выбери `overlay.html`.
   Ширина 400–480, высота от 220.
4. Посмотреть пример без стрима: добавь к адресу `?demo=1`.

## Безопасность

- Проверить, что файл не подменили, можно по `SHA256SUMS.txt`:
  в PowerShell `Get-FileHash .\tfy-windows-x64.zip` — значение должно совпасть.
- Скачивай t.fy **только отсюда**. Если кто-то присылает «t.fy» с другого сайта, не запускай.
- Программа не просит твой пароль от Twitch: вход идёт через официальную страницу Twitch.
  Вход в Steam в приложении тоже идёт на странице самого Steam, список игр остаётся на телефоне.
  Расширение спрашивает разрешение и берёт у Steam только список игр, программа читает его из файлов Steam на компьютере.
- Все баллы и покупки считает сервер. Изменённая программа не может начислить себе баллы
  или повлиять на чужие: сервер проверяет вход через Twitch, время просмотра, дневные лимиты и частоту запросов.
- Чат для OBS работает без входа и токенов. Токены донатов хранятся только в твоём `config.js`,
  не отправляй этот файл другим.

## Нашёл баг?

Напиши стримеру [torry_fy на Twitch](https://www.twitch.tv/torry_fy): опиши, что делал и что пошло не так,
приложи скриншот.

## Лицензия

Клиент t.fy основан на [Chatterino](https://github.com/Chatterino/chatterino2) (MIT),
текст лицензии лежит в архиве (`LICENSE.txt`). Расширение и чат для OBS распространяются по
[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0):
бесплатно для некоммерческого использования.

---

## English

t.fy is a Twitch chat kit: a desktop client, an Android app, a browser extension and an OBS chat overlay.
This repository holds **ready-to-use programs only** — grab them from
**[Releases](https://github.com/torryfy/tfy-download/releases/latest)**.

| File | What it is |
|---|---|
| `tfy-windows-x64.zip` | t.fy desktop client for Windows 10/11 (64-bit) |
| [`tfy-android.apk`](https://github.com/torryfy/tfy-download/releases/tag/android-v0.4.4) | App for phones and tablets, Android 8.0 or newer (its own page) |
| `tfy-extension-chromium.zip` | Extension for Chrome, Opera, Edge, Brave |
| `tfy-overlay.zip` | Transparent chat for OBS (Browser Source) |
| `SHA256SUMS.txt` | File checksums |

### Features
- **t.fy points** earned by watching: a ★ badge, a **shimmering nick** or a **highlighted message**
  (shown as a big card, on stream too).
- **Your own nick style:** 7 presets or 2–4 custom colors, 4 animations, 6 fonts — the same in the client,
  in the browser (7TV included) and in OBS.
- **Desktop client:** themes, a resizable profile card with sub age, known-bot list and ban history,
  DonationAlerts / DonatePay cards.
- **Twitch drops:** finds streams that reward watching for the games of your Steam and shows the minutes.
- **Android app:** streams and chat, drops for the games of your Steam library, points, stream notifications.
- **OBS chat:** transparent, 7TV / BTTV / FFZ emotes, badges, nick styles and point purchases.

### Install
**Client:** run `tfy-setup.exe` (no admin rights needed; if SmartScreen appears, click
**More info → Run anyway**). t.fy updates itself: it checks for new versions, verifies the installer by
SHA-256 and installs it. A portable copy is in `tfy-windows-x64.zip`. Sign in with Twitch. Points and purchases need a **t.fy key** from the streamer, bound to your Twitch account
(enter it in the t.fy settings tab or in the extension popup). To update, unzip the new version over the old folder.

**Android:** open [the app page](https://github.com/torryfy/tfy-download/releases/tag/android-v0.4.4) on the phone, download `tfy-android.apk`, open it and allow the browser to install apps.
New versions are announced in the app's profile and install over the old one.
In the Drops tab connect Steam (login on Steam's own page; only the list of games is taken and the login is wiped from the phone)
or add games with "+", then turn on auto-watching. Drops need a t.fy key: "Get a t.fy key" opens the author's channel.
Watching with the screen off is off by default: Twitch does not approve of watching with nobody there, so it is at your own risk.

**Extension:** unzip `tfy-extension-chromium.zip` to a folder you will keep, open `chrome://extensions`
(or `opera://extensions`, `edge://extensions`), turn on **Developer mode**, click **Load unpacked**
and pick the folder with `manifest.json`.

**Drops on a PC:** in the client ◆ menu → "Twitch drops" (Steam games of this computer). Auto-watching is in the extension:
t.fy icon → Drops → connect Steam or add games → turn on. It needs a t.fy key and is at your own risk; you claim the rewards yourself.

**OBS chat:** unzip `tfy-overlay.zip`, open `config.html`, set your channel, download `config.js` into the same
folder. In OBS add a **Browser** source with **Local file** → `overlay.html` (width 400–480, height 220+).
Add `?demo=1` to preview.

### Security
- Verify downloads against `SHA256SUMS.txt` (`Get-FileHash <file>` in PowerShell).
- Download t.fy **only from here**.
- t.fy never asks for your Twitch password — sign-in goes through Twitch's own page.
- Points and purchases are decided by the server: a modified client cannot grant itself points or touch anyone
  else's — the server checks the Twitch sign-in, watch time, daily caps and request rates.

### License
The client is based on [Chatterino](https://github.com/Chatterino/chatterino2) (MIT; the license is in the zip).
The extension and the OBS chat are under
[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
