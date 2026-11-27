# FischQOL

Запуск конфигурации и бота одной командой:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/CloseTape12/FischQOL/main/loader.luau"))()
```

После загрузки нажмите Start на панели. Автозапуск выключен.

Встроенный конфиг требует **Controlled** для Tryhard Rod, использует обычные **Enchant Relic** и разрешает покупку новых реликвий у Merlin при нехватке. Число попыток не ограничено.

- [Конфиг с русскими комментариями](examples/progression-config.luau).
- [Полный справочник настроек](docs/configuration.md).
- [Как обновлять загрузчик](docs/github-loader.md).

Настройки уже включены в loader.luau. Для постоянного изменения отредактируйте examples/progression-config.luau в локальном Fisch_fork, выполните npm run verify и загрузите обновлённый loader.luau в корень этой ветки. Одно редактирование отдельного примера на GitHub не пересобирает loader.

Локально пройдены 114 тестов. Изменение настроек работающего экземпляра доступно через getgenv().FischProgressionFork:Pause(), Configure(...) и Resume().
