# CONVENTIONS — dedicated-сервер и room-оркестратор

## Где что живёт на VPS (153.51.172.141)

- Код оркестратора: `/opt/2dstrike/tools/room_orchestrator/orchestrator.py`
- Юнит: `room-orchestrator.service` (`KillMode=process`, `User=gameserver`)
- Конфиг: `/etc/2dstrike/room-orchestrator.toml`
- Секреты: `/etc/2dstrike/room-orchestrator.env` (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`)
- Статус-файлы дочерних серверов: `/opt/2dstrike/run/room-status/<request_id>.json`

## Инвариант живости комнаты

`game_rooms.heartbeat_at` обязан двигаться, пока комната жива. Оркестратор
публикует комнату **на каждом цикле осмотра** (`_inspect`, раз в ~10 с) через
`worker_publish_room`, и именно этот вызов обновляет `heartbeat_at`.

Если публикация происходит один раз (в момент готовности), `heartbeat_at`
замирает, и `purge_stale_rooms()` (pg_cron в Supabase, раз в минуту, порог 60 с)
удаляет строку через минуту после публикации. Внешне это выглядит так: комната
появляется в онлайн-браузере и исчезает через ~60 с, хотя game_server продолжает
работать до `idle_timeout` (600 с) и закрывается как `idle_timeout`.

Проверка после любого деплоя оркестратора:

```bash
ssh ubuntu@153.51.172.141 "sudo -n journalctl -u room-orchestrator --since '-5 min' -o cat | grep -c 'room published'"
# heartbeat_at в game_rooms должен быть свежее 10 секунд, пока комната жива
```

## Деплой оркестратора

1. Бэкап: `sudo -n cp -a orchestrator.py orchestrator.py.bak-YYYYMMDD`
2. Заливка файла из репозитория, затем сверка контрольных сумм:
   `sha256sum` локально и `sudo -n sha256sum` на сервере — обязаны совпадать.
3. Проверка синтаксиса без создания `.pyc`:
   `sudo -n python3 -c "compile(open('/opt/2dstrike/tools/room_orchestrator/orchestrator.py').read(),'o.py','exec')"`
4. `sudo -n chown gameserver:gameserver ... && sudo -n systemctl restart room-orchestrator`
5. `systemctl is-active` + журнал за последнюю минуту.

Серверный файл — не источник истины. Источник истины — `tools/room_orchestrator/orchestrator.py`
в этом репозитории; любая правка «на месте» считается патчем и должна вернуться в репозиторий.

## Порты

- Оркестратор держит пары UDP: `port` и `port+1`.
- Посторонние `game-server@NNNN` занимают порты из диапазона (7777–7877) и ломают
  спавн. Перед тестами проверять `sudo -n ss -lunp | grep -E ':777[0-9]|:78[0-7][0-9]'`.
- 2026-11-28 снят `game-server@7777` (занимал 7777 и 7778), `disable` выполнен.

## Открытый вопрос: порог purge

`purge_stale_rooms()` живёт в pg_cron внутри Supabase. Схема `cron` не отдаётся
через PostgREST (`PGRST106`), `psql` на VPS нет, поэтому расписание и тело функции
не прочитаны. Порог 60 с и запуск раз в минуту известны только по комментариям в
`supabase/migrations/20261127_worker_publish_room_ip.sql`. Менять порог миграцией
без тела функции нельзя — сначала нужно выгрузить его из дашборда Supabase.

## Слоты оружия: массивы из Godot — копии

`GameLevel._weapon_slots` — `string[]` (PackedStringArray), а
`GameLevel._slots_array()` и `LifecycleAccess.Arr(level, "_weapon_slots")` отдают
`Godot.Collections.Array` — **копию**. В GDScript массив был общим по ссылке,
поэтому после портирования на C# магазин, подбор с земли и лут меняли копию, а
поле уровня оставалось прежним: купленный пистолет исчезал после смены слота, и
в руках оказывался топор.

Правило: любая запись в массив слотов в `scripts/game/modules/GameShopIntegration*.cs`
обязана сопровождаться `LifecycleAccess.SlotsWriteBack(_game_level, slots)`.
Проверка — гейт `tools/gates/ShopSlotPersistGate.cs` (в том числе сканирует
источник: ни одна запись слотов не осталась без записи обратно).

## Режимы: выбор стороны и прочность баз

- Выбор стороны разрешён только пяти режимам (Командный бой, Командный бой -
  Счёт, Закладка бомбы, Захват флага, Защита базы). Список — в
  `ModeRegistry.team_select_allowed(name)`; `show_team_select()` (в `BaseMode.Team`
  и `TeamDeathmatch`) начинается с этой проверки. Новый режим без выбора стороны
  добавлять в список нельзя.
- Бомба — виртуальный 4-й слот (`BombSlotController`), в `_weapon_slots` её нет.
  Носитель рисуется тайлом `player-bomb_red`/`player-bomb_blue` из атласа 16
  (`BombMode.CarrierSprite`).
- У баз «Защиты базы» `hp` в сцене равен 100, а режим считает прочность по
  `BaseDefense.BaseHp = 2000`. Регистрация баз обязана переписывать `body.hp` и
  `body.max_hp`, иначе одного попадания (127) хватает для «уничтожения».
- Регрессии по всем трём пунктам — гейт `tools/gates/ModesFixGate.cs`.

## Режим без выбора стороны обязан сам задать `_team`

В режимах вне `team_select_allowed` (`Джагернаут`, `Призрак`, `FFA`) сторона в
`GameLevel._team` офлайн пустая, а ветка спавна локального игрока в `start()`
начинается с проверки стороны. Без дефолта режим стартует без игрока: камера
показывает середину карты, TAB показывает ботов. Дефолт ставится в самом режиме
(`Ghost.cs`, `Juggernaut.cs`): `_team = "blue"` + дублирование в `game_params`,
а роль отряда назначается уже после спавна.

Проверка — гейт `tools/gates/AllModesSpawnGate.cs`: по каждому режиму из
`ModeRegistry.implemented_names()` спавн, HP, позиция в границах карты, камера у
игрока, HUD, роли; плюс отдельный блок «локальный игрок обязан стать Джагернаутом».

## Режим «Призрак»: боты не видят призрака, призракам-ботам — только топор

- Призрак скрыт от ботов: `Ghost.is_ghost_hidden_for_ai(node)` возвращает true,
  пока не идёт окно вспышки после взмаха топором (`show_ghost_flash`, словарь
  `_flashUntil` по instance id). `BotAI.Senses._fill_enemies` и
  `_find_nearest_visible` пропускают такие цели, иначе боты расстреливают
  призрака в тот же кадр.
- Призрак-боту `Ghost._force_ghost_bots_loadout` выдаёт только топор:
  `spawner.equip_bot/equip_bot_melee(bot, "axe")`, лишние стволы в `WeaponPivot`
  скрываются.
- В `Juggernaut` локальная загрузка через `weaponMgr.Call("equip_weapon", ...)` с
  3 аргументами давала `Nonexistent function` (метод C# ждёт 4 аргумента) —
  вызывать напрямую `weaponMgr.equip_weapon(..., GameWeaponManager.MAG_KEEP)`.
- `tools/gates/RoundsParityGate.cs` гоняет полные лестницы всех 8 режимов офлайн и
  на `ServerGameLoop` при `Engine.TimeScale=5` (при 20 боты успевали убить цель за
  кадр перехода — флап). Регрессия — `GhostLoadoutGate.cs` (скрытность и топор
  призрака-бота).

## Гейты: финализация до `Quit`

`GateBase.Finish()` перед `GetTree().Quit()` снимает и освобождает дочерние узлы и
прогоняет `GC.Collect()` + `GC.WaitForPendingFinalizers()`. Без этого C#-обёртки
объектов Godot, оставшиеся в статических ссылках игры, финализируются во время
выхода движка: `ModesFixGate` печатал зелёный вердикт и падал SIGSEGV (397 утёкших
объектов, ~40 % прогонов под `--jobs 2`). После правки — 2 объекта и 5/5 прогонов
с кодом 0.
