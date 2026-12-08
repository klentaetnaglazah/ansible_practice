# Инвентаризация Ansible

## inventory.ini

Алиасы и адреса серверов:

- `web1` — `ansible_host=127.0.0.1`, `ansible_port=22`, `ansible_user=root`
- `web2` — `ansible_host=127.0.0.1`, `ansible_port=2222`, `ansible_user=root`
- `localhost` — `ansible_connection=local`

Группы:

- `staging` — `web1`
- `production` — `web2`
- `webservers` — дети: `staging`, `production`
- `ungrouped` — `localhost`

## Пройденные проверки

### 1. Структура инвентаря

```
ansible-inventory -i inventory.ini --graph
```

Результат:

```
@all:
  |--@ungrouped:
  |  |--localhost
  |--@web1:
  |  |--web1
  |--@web2:
  |  |--web2
  |--@webservers:
  |  |--@staging:
  |  |  |--web1
  |  |--@production:
  |  |  |--web2
```

Группа `webservers` включает `staging` и `production`, в каждой по одной машине.

### 2. Проверка всех веб-серверов

```
ansible webservers -i inventory.ini -m ping
```

Результат:

```
web2 | SUCCESS => { "ping": "pong" }
web1 | SUCCESS => { "ping": "pong" }
```

Отвечают оба сервера.

### 3. Проверка группы staging

```
ansible staging -i inventory.ini -m ping
```

Результат:

```
web1 | SUCCESS => { "ping": "pong" }
```

Отвечает только `web1`.

### 4. Проверка с ограничением --limit web2

```
ansible webservers -i inventory.ini -m ping --limit web2
```

Результат:

```
web2 | SUCCESS => { "ping": "pong" }
```

Отвечает только `web2`.

### 5. Проверка localhost

```
ansible localhost -i inventory.ini -m ping
```

Результат:

```
localhost | SUCCESS => { "ping": "pong" }
```

Локальная проверка возвращает `pong`, `localhost` виден в группе `ungrouped`.

### 6. Параметры подключения в inventory

Команды выполняются без флага `-u`; SSH-пользователь (`ansible_user`) и адрес (`ansible_host`) хранятся только в `inventory.ini`.