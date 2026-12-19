# OWNER.md — справка владельца дерева

Для владельца (Дениса). Секретов здесь нет: bearer-токен MCP и пароли пользователей
живут только в конфигурации сервера и в личной переписке.

## Топология (проверено 19.12.2026)

- Домен: `genealogy.weatherpath.ru` (DNS указывает на WAN-адрес роутера).
- Путь извне: WAN tcp **8443** → ферма (LAN 192.168.0.37), порт 8443.
- Ферма: docker-стек `~/apps/genealogy`, вход — Caddy (self-signed, `tls internal`):
  - `/mcp` → `genealogy-mcp:3000` (проверка bearer-токена);
  - остальное → `genealogy-web:5000` (SPA Gramps Web; наружу не публикуется — только через Caddy).

## Порты

| Порт | Статус 19.12.2026 |
|---|---|
| WAN **8443** → 8443 | **рабочий вход**: сайт 200, MCP 401 без токена — подтверждено с 4 внешних точек check-host.net |
| WAN 4443 → ферма:8445 | мёртв: TCP открыт, но TLS-handshake падает; HTTPS на 8445 не отвечает. NAT-правило на Mikrotik устарело — убрать или починить слушателя на 8445 |

## Проверка доступности

```bash
# MCP жив: без токена обязан ответить 401 Unauthorized
curl -k https://genealogy.weatherpath.ru:8443/mcp

# Сайт жив: код 200 (SPA Gramps Web)
curl -k -o /dev/null -w '%{http_code}\n' https://genealogy.weatherpath.ru:8443/

# Честная проверка извне: check-host.net → Check HTTP / Check TCP
# (host: genealogy.weatherpath.ru, порт 8443)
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

## Открытые хвосты

- Мёртвое правило 4443→8445 (см. «Порты»).
- Карта портов в аудите home-infra от 15.12.2026 устарела (считала 4443 рабочим входом).
