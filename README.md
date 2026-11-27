# FischQOL

**Конфиг редактируется в executor, основной код загружается по ссылке.**

Скопируйте [launch.luau](launch.luau) целиком в executor: в нём настройки с русскими комментариями, а в конце уже есть короткая строка загрузки. Меняйте настройки прямо в своей вставке.

Минимальный пример:

```lua
getgenv().FischProgressionForkSettings = {
    autoStart = false, -- Ждать кнопки Start.
    enchanting = {
        buyRelics = false, -- Не покупать новые реликвии.
        rods = {
            ["Tryhard Rod"] = {
                primary = {"Controlled"}, -- Требовать именно Controlled.
                secondary = "", -- Не требовать вторичного энчанта.
                relics = {"Enchant Relic"}, -- Использовать обычные Enchant Relic.
            },
        },
    },
}
loadstring(game:HttpGet("https://raw.githubusercontent.com/CloseTape12/FischQOL/main/loader.luau"))()
```

loader.luau читает вашу FischProgressionForkSettings и не перезаписывает её примером конфига. При autoStart=false после загрузки нажмите Start.

Для изменения конфига не нужно менять код на GitHub или пересобирать бота: отредактируйте свою вставку и выполните её заново. Один только конфиг не меняет уже работающий экземпляр; можно также использовать Pause → Configure → Resume.

- [Расширенный конфиг + ссылка](launch.luau).
- [Полная инструкция](docs/github-loader.md).
- [Все доступные настройки](docs/configuration.md).
- [Локальная проверка: 114 тестов](docs/configuration-validation.md).
