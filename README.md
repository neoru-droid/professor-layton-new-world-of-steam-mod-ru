# Professor Layton and the New World of Steam: Мод-меню «Полевой саквояж Профессора» v1.0.2, таблица .CT и стартовый сейв [EN / RU]

![Обложка релиза](media/cover_wide.png)

Комплект для **Professor Layton and the New World of Steam** (`Ver. 1.01`, Build `27450458`, UE 5.8, `LaytonGame-Win64-Shipping.exe`):

- **Внутриигровое мод-меню «Полевой саквояж Профессора» (`winhttp.dll`, v1.0.2, RU / EN)** - доступно бесплатно в [Releases](https://github.com/neoru-droid/professor-layton-new-world-of-steam-mod-ru/releases/latest).
- **Обратимая таблица Cheat Engine (`.CT`, RU + EN, v1.0)** - доступна бесплатно в [Releases](https://github.com/neoru-droid/professor-layton-new-world-of-steam-mod-ru/releases/latest).
- **Чистый стартовый сейв (`Slot1.sav`, 500 монет подсказок, 0 пикаратов, 0/0 загадок)** - доступен бесплатно в [Releases](https://github.com/neoru-droid/professor-layton-new-world-of-steam-mod-ru/releases/latest).

## 1. Мод-меню «Полевой саквояж Профессора» (v1.0.2, бесплатно)

- Кожаный разворот на 5 вкладок по клавише `Insert` с родными иконками игры, сургучными тумблерами, переключением `RU / EN` и отключаемым латунным мини-баром.
- Мгновенное решение активной загадки по `F6`, бесплатные подсказки, защита от штрафа пикаратов (`F4`), радар Койндара и аналоговый хронометр темпа (`0.5x - 5.0x`).
- Архив тайн с автоматическим бэкапом сейвов перед первым нажатием, восстановление бэкапа в 1 клик, стартовый пресет на `500` монет и сброс всех эффектов (`Alt+0`).
- Что нового в `v1.0.2`: ускорен цикл опроса памяти до `0.36 мс` без просадок FPS, включён строгий динамический поиск `ProcessEvent` и флагов уничтожения UE 5.8, добавлена защита при запуске вне Steam, подтверждён полный цикл отката сейвов с чистым выходом и повторным запуском.

**Установка (Windows):** распакуй `ProfessorLaytonNewWorldOfSteam-ModMenu-v1.0.2.zip` в корень игры, чтобы `winhttp.dll` лёг в `L5LT_UE\Binaries\Win64\` рядом с `LaytonGame-Win64-Shipping.exe`. Запусти игру и нажми `Insert`. Для удаления закрой игру и удали `winhttp.dll` и `layton_mod.ini`.

**Steam Deck / Linux:** добавь в параметры запуска Steam строку `WINEDLLOVERRIDES="winhttp=n,b" %command%`.

## 2. Таблица Cheat Engine (`.CT` RU / EN, v1.0)

- Подсказки за 0 монет во всех головоломках.
- Защита от штрафа пикаратов при неверных ответах.
- Постоянно видимый радар Койндара при осмотре локаций.
- Ускорение темпа мира `2.0x` с полным возвратом на `1.0x`.
- Разовое пополнение `+50` монет и `+500` пикаратов, живые указатели и `Panic Reset`.

**Запуск:** открой `ProfessorLaytonNewWorldOfSteam_RU_v1.0.CT` (или `EN`) в Cheat Engine 7.5+, подключись к `LaytonGame-Win64-Shipping.exe`, включи верхнюю строку `[Включить] Professor Layton: поиск памяти UE 5.8` и отмечай нужные пункты.

## 3. Стартовый сейв (`Slot1.sav`)

- Чистый старт в аэропорту Стим-Байсона сразу после пролога и обучения (`500` монет подсказок, `0` пикаратов, `0` решённых загадок).
- Проверено на разных профилях `SteamID64`: сейв не привязан к аккаунту.
- Закрой игру, нажми `Win+R` и открой `%USERPROFILE%\AppData\LocalLow\LEVEL5 Inc_\Professor Layton and the New World of Steam\Remote\Users\<твой SteamID64>\` (если папки ещё нет, создай её или один раз сохранись в игре), сделай копию своих файлов, скопируй туда `Slot1.sav` и загрузи слот `Layton` через «Продолжить -> Загрузить».

## English Summary

- **Professor's Field Satchel Mod-Menu (`winhttp.dll`, v1.0.2, EN / RU, Free in Releases):** 5-tab leather folio (`Insert`), `F6` instant puzzle solve, Free Hints, `F4` No Picarat Penalty, Coindar Radar, brass speed dial (`0.5x - 5.0x`), Secrets Archive with auto-backup, and 1-click Save Restore. Extract `ProfessorLaytonNewWorldOfSteam-ModMenu-v1.0.2.zip` into the game root (`L5LT_UE\Binaries\Win64\winhttp.dll`). Steam Deck: `WINEDLLOVERRIDES="winhttp=n,b" %command%`.
- **Reversible Cheat Engine `.CT` table (v1.0, EN + RU)** and **portable 500-Coin Starter Save (`Slot1.sav`)** are also included in Releases.

## Ссылки

- Страница игры, демо и русификатор: https://neoru-droid.com/games/professor-layton-new-world-of-steam/
- Русификатор текста (Трек 1, бесплатно): https://github.com/neoru-droid/professor-layton-new-world-of-steam-ru
- Поддержка и ранний доступ к новинкам (Boosty): https://boosty.to/cd_tixo
- Канал обновлений (Telegram): https://t.me/neoru_droid
