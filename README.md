![luci-app-podkop-autoadd — Podkop AutoAdd](docs/overview.png)

**Podkop AutoAdd** отслеживает неудачные подключения выбранных устройств и пополняет списки [Podkop](https://github.com/itdoginfo/podkop). Удобно, когда на приставке или телевизоре не открывается приложение, а список его серверов неизвестен.

[Установка](#установка) · [Настройки](docs/reference.md#настройки) · [Диагностика](docs/reference.md#диагностика) · [Справочник](docs/reference.md)

| Что появилось в списке|Как это читать |
| ---|--- |
| Домен|Имя удалось связать с подключением |
| IP-адрес|Для маршрутизации используется адрес узла |
| Временная запись UDP|Адрес ещё ждёт подтверждения |

## Проверка на одном устройстве

1. Откройте **Services → Podkop AutoAdd** в LuCI и добавьте устройство в список отслеживаемых.
2. Запустите на нём приложение, с которым возникла проблема. Дождитесь повторной попытки подключения.
3. Проверьте новые домены и IP в LuCI. Откройте приложение ещё раз и проверьте результат.

## Установка

Нужны OpenWrt с fw4, LuCI и настроенный Podkop с FakeIP. Поддерживается только IPv4. Подключитесь к роутеру по SSH.

```sh
curl -fsSL https://raw.githubusercontent.com/DarkSailas/luci-app-podkop-autoadd/main/install.sh -o /tmp/luci-app-podkop-autoadd.sh &&
  sh /tmp/luci-app-podkop-autoadd.sh
```

При переходе с `luci-app-gamefix` установщик перенесёт настройки и список устройств.

[Совместимость со списками Podkop](docs/reference.md#совместимость-со-списками-podkop) · [Обновление](docs/reference.md#обновление) · [MIT](LICENSE)
