# OWNER.md — справка владельца дерева

Для владельца (Дениса). Секретов здесь нет: bearer-токен MCP и пароли пользователей
живут только в конфигурации сервера и в личной переписке.

## Топология (актуальна на 19.12.2026)

- Домен: `genealogy.weatherpath.ru` (DNS указывает на WAN-адрес роутера).
- **Вход 1 (основной):** WAN tcp **8443** → ферма 192.168.0.37:8443 — общий Caddy фермы
  (контейнер `family-call-caddy`; site genealogy добавлен 08.12.2026): TLS **Let's Encrypt**
  (HTTP-01 через :80), `/mcp` → `192.168.0.37:5050` (`genealogy-mcp`),
  `/` → `192.168.0.37:5000` (`genealogy-web`).
- **Вход 2 (запасной):** WAN tcp **4443** → ферма :8445 → собственный Caddy стека
  `~/apps/genealogy` (контейнер `genealogy-caddy:443`, self-signed `tls internal`):
  `/mcp` → `genealogy-mcp:3000`, остальное → `genealogy-web:5000` (внутри docker-сети стека).

## Порты

| Порт | Статус 19.12.2026 |
|---|---|
| WAN **8443** → 8443 | **основной рабочий вход** (общий Caddy фермы, Let's Encrypt): сайт 200, MCP 401 без токена — подтверждено с 4 внешних точек check-host.net |
| WAN **4443** → 8445 | **запасной вход, починен 19.12.2026**: сайт 200, MCP 401 — подтверждено с 4 внешних точек. Причина аварии: при правках 08.12.2026 из `Caddyfile` стека потерялась директива `tls internal` — ACME через NAT не проходит, и Caddy отвечал TLS-alert. Фикс: директива возвращена, `genealogy-caddy` перезапущен; бэкап конфига перед правкой — `~/apps/genealogy/Caddyfile.bak-fix4443-20261219` |

## Проверка доступности

```bash
# MCP жив: без токена обязан ответить 401 Unauthorized
curl -k https://genealogy.weatherpath.ru:8443/mcp
curl -k https://genealogy.weatherpath.ru:4443/mcp

# Сайт жив: код 200 (SPA Gramps Web)
curl -k -o /dev/null -w '%{http_code}\n' https://genealogy.weatherpath.ru:8443/
curl -k -o /dev/null -w '%{http_code}\n' https://genealogy.weatherpath.ru:4443/

# Честная проверка извне: check-host.net → Check HTTP / Check TCP
# (host: genealogy.weatherpath.ru, порты 8443 и 4443)
```

## Роли пользователей Gramps Web

Актуальная шкала (источник: gramps-web-api, `gramps_webapi/auth/const.py`):

| Значение | Роль |
|---|---|
| 0 | Guest |
| 1 | Member (чтение) |
| 2 | Contributor (внесение данных) |
| 3 | Editor |
| 4 | Owner |
| 5 | Admin |

Read-only пользователю — `--role 1`. В `docker-compose.example.yml` было `--role 2`
(Contributor — с правом записи), исправлено на `--role 1`.

## Процедуры

1. **Выдать учётку сайта** — в интерфейсе Gramps Web (администрирование) или внутри
   контейнера `genealogy-web`:
   `python3 -m gramps_webapi --config /app/config/config.cfg user add <логин> 'ПАРОЛЬ' --role 1 --email <почта>`
2. **Выдать / ротировать bearer-токен MCP** — токен задаётся в конфигурации стека
   (`MCP_AUTH_TOKEN`); после изменения перезапустить контейнер `genealogy-mcp`.
   Один токен — на один MCP-инстанс: ротация основного отключает всех его пользователей
   сразу; персональный доступ — отдельный read-only инстанс (`docker-compose.example.yml`).
3. **Доступ с нового устройства** — семье: README «Канал 1»; агентам: README «Канал 2».
4. **Если TLS на 4443 снова упадёт (TLS-alert при открытом TCP)** — первым делом проверить
   наличие `tls internal` в `~/apps/genealogy/Caddyfile` и перезапустить `genealogy-caddy`.

## Открытые хвосты

- По портам genealogy открытых хвостов нет (4443 починен 19.12.2026, см. «Порты»).
- Карта портов в аудите home-infra от 15.12.2026 не отражала вход 8443 (общий Caddy
  фермы) — актуальная карта в этом файле.
