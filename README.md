# Лабораторна робота №1. DNS

| Поле | Значення |
|---|---|
| ПІБ | Моргун Андрій Семенович |
| Група | ІПЗ-2.01 |
| Номер за списком | 24 |
| Ідентифікатор | `se-201-24` |
| Дата виконання | 13.12.2026 |
| Середовище | Windows, WSL2 Debian 13, Docker; контейнери Ubuntu 24.04 зі стенда викладача |
| Версія dig | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

**Мета роботи:** розібратися з ієрархією DNS, налаштувати власну DNS-зону та перевірити, як кешування впливає на оновлення записів і доступність сервісу.

Для роботи використано [стенд викладача](https://github.com/sergeyscherba/opism-lab-DNS) (коміт `9401f9d448ffe71b90700bcae3a5ba8ea83ac008`) і бланк `лб1-DNS-бланк.md`. Варіант отримано через `gen.py --student se-201-24` зі стандартною сіллю `opism-2026`. Замість Codespaces стенд запущено локально через Docker. DNS- та HTTP-запити виконувалися в контейнері студента.

Час у виводі контейнерів наведено в UTC, а в мітках запуску команд — із часовим зсувом `+03:00`, як у вихідному журналі. Повний журнал вимірювань: [measurements.json](measurements.json).

## Параметри варіанта

| Параметр | Значення |
|---|---|
| Зона | `se-201-24.lab` |
| Авторитативний сервер | `10.53.1.1` |
| $TTL | 90 с |
| TTL SOA | 45 с |
| SOA minimum | 60 с |
| Псевдонім | `docs` → `www` |
| Другий хост | `edge`, A `10.53.0.81`, TTL 20 с |
| Пріоритет MX | 30 |
| TXT | `lab-token=5b301a5b` |
| Ім’я для завдання 5 | `new-fyoxr.se-201-24.lab` |

Повна картка: [variant-se-201-24.md](variant-se-201-24.md).

## Підготовка стенда

```bash
python3 gen.py --student se-201-24 --bind-addr 127.0.0.1
sed -i 's/\r$//' image/*.sh
docker build -t dnslab:latest image/
docker compose -f stand/compose.yaml up -d
python3 check.py --stand stand --smoke
docker compose -f stand/compose.yaml exec se-201-24 bash -l
```

Під час першого запуску виникла помилка `exec /usr/local/bin/lab-entry failed: No such file or directory`. Причиною був формат закінчення рядків CRLF у скриптах після завантаження через Git у Windows. Після заміни CRLF на LF та повторної збірки стенд запрацював. Налаштування DNS, затримки серверів і політики кешування залишилися стандартними. Порт термінала прив’язано до localhost.

Замість допоміжних команд `zone-check`, `zone-reload`, `named-stop` і `named-start` у журналі наведено відповідні команди BIND: `named-checkzone`, `rndc reload`, `rndc stop` та `named -u bind -c /lab/named.conf`.

**Команда (21:20:15.376+03:00):**

```bash
date -Iseconds; dig -v; curl --version | head -1; named -v
```

```text
2026-12-13T18:20:15+00:00
curl 8.5.0 (x86_64-pc-linux-gnu) libcurl/8.5.0 OpenSSL/3.0.13 zlib/1.3 brotli/1.1.0 zstd/1.5.5 libidn2/2.3.7 libpsl/0.21.2 (+libidn2/2.3.7) libssh/0.10.6/openssl/zlib nghttp2/1.59.0 librtmp/2.3 OpenLDAP/2.6.10
BIND 9.18.39-0ubuntu0.24.04.9-Ubuntu (Extended Support Version) <id:>
DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu
```

**Команда (21:20:17.984+03:00):**

```bash
python3 check.py --stand stand --smoke
```

```text
OK   se-201-24  auth_soa=yes resolver-a=['10.53.1.1'] resolver-b=['10.53.1.1']

```

## Завдання 1. Складові URI

### 1.1. Розбір

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http | — | www.se-201-24.lab | 80 (за замовч.) | /orders/search | from=74&q=asc | results |
| 2 | http | — | docs.se-201-24.lab | 80 (явно) | /search/ | from=%D0%BA%D0%B8%D1%97%D0%B2 | — |
| 3 | http | user:pass | edge.se-201-24.lab | 80 (за замовч.) | /orders | — | section-2 |
| 4 | https | — | www.se-201-24.lab | 4443 (явно) | /orders/../search | — | — |
| 5 | mailto | — | — | — | admin@se-201-24.lab | subject=orders | — |

| № | Ім’я для DNS | HTTP Host | Request target |
|---|---|---|---|
| 1 | www.se-201-24.lab | www.se-201-24.lab | /orders/search?from=74&q=asc |
| 2 | docs.se-201-24.lab | docs.se-201-24.lab | /search/?from=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 | edge.se-201-24.lab | edge.se-201-24.lab | /orders |
| 4 | www.se-201-24.lab | www.se-201-24.lab:4443 (очікуваний) | /search для звичайного curl (очікуваний) |
| 5 | HTTP/DNS-запит у цьому досліді не виконується | — | — |

У четвертому URI порт 4443 недоступний, тому значення Host і request target наведено теоретично. Для `mailto` HTTP-запит не виконується; MX-запити можуть виникнути вже під час надсилання листа.

У другому URI параметр `from` після декодування має значення **київ**. У п’ятому URI адреса `admin@se-201-24.lab` є шляхом схеми `mailto`, а не окремими полями userinfo і host.

### 1.2. Перевірка після створення записів зони

У перших трьох запитах fragment не передається серверу. Для `docs` DNS повертає CNAME, але в HTTP-заголовку Host залишається `docs.se-201-24.lab`. Стандартний порт 80 у Host не вказується, а параметри query передаються в закодованому вигляді.

**Команда (21:20:24.997+03:00):**

```bash
curl --max-time 10 -v 'http://www.se-201-24.lab/orders/search?from=74&q=asc#results'
```

```text
server: web-a
Host: www.se-201-24.lab
request URI: /orders/search?from=74&q=asc
path: /orders/search
query: from=74&q=asc
client: 10.53.1.1
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host www.se-201-24.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.se-201-24.lab (10.53.0.80) port 80
> GET /orders/search?from=74&q=asc HTTP/1.1
> Host: www.se-201-24.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Sun, 13 Dec 2026 18:20:25 GMT
< Content-Type: text/plain
< Content-Length: 140
< Connection: keep-alive
< 
{ [140 bytes data]

100   140  100   140    0     0    98k      0 --:--:-- --:--:-- --:--:--  136k
* Connection #0 to host www.se-201-24.lab left intact
```

**Команда (21:20:25.320+03:00):**

```bash
curl --max-time 10 -v 'http://docs.se-201-24.lab:80/search/?from=%D0%BA%D0%B8%D1%97%D0%B2'
```

```text
server: web-a
Host: docs.se-201-24.lab
request URI: /search/?from=%D0%BA%D0%B8%D1%97%D0%B2
path: /search/
query: from=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host docs.se-201-24.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to docs.se-201-24.lab (10.53.0.80) port 80
> GET /search/?from=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: docs.se-201-24.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Sun, 13 Dec 2026 18:20:25 GMT
< Content-Type: text/plain
< Content-Length: 161
< Connection: keep-alive
< 
{ [161 bytes data]

100   161  100   161    0     0   171k      0 --:--:-- --:--:-- --:--:--  157k
* Connection #0 to host docs.se-201-24.lab left intact
```

**Команда (21:20:25.632+03:00):**

```bash
curl --max-time 10 -v 'http://user:pass@edge.se-201-24.lab/orders#section-2'
```

```text
server: web-b
Host: edge.se-201-24.lab
request URI: /orders
path: /orders
query: 
client: 10.53.1.1
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host edge.se-201-24.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.81
*   Trying 10.53.0.81:80...
* Connected to edge.se-201-24.lab (10.53.0.81) port 80
* Server auth using Basic with user 'user'
> GET /orders HTTP/1.1
> Host: edge.se-201-24.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Sun, 13 Dec 2026 18:20:25 GMT
< Content-Type: text/plain
< Content-Length: 100
< Connection: keep-alive
< 
{ [100 bytes data]

100   100  100   100    0     0  58962      0 --:--:-- --:--:-- --:--:--   97k
* Connection #0 to host edge.se-201-24.lab left intact
```

Заголовок `Authorization: Basic dXNlcjpwYXNz` декодується у `user:pass`. Base64 є кодуванням, а не шифруванням.

**Команда (21:20:26.223+03:00):**

```bash
printf '%s' dXNlcjpwYXNz | base64 -d; echo
```

```text
user:pass

```

**Команда (21:20:25.933+03:00):**

```bash
curl --max-time 10 -v https://www.se-201-24.lab:4443/orders/../search
```

```text

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host www.se-201-24.lab:4443 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:4443...
* connect to 10.53.0.80 port 4443 from 10.53.1.1 port 34108 failed: Connection refused
* Failed to connect to www.se-201-24.lab port 4443 after 0 ms: Couldn't connect to server

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
* Closing connection
curl: (7) Failed to connect to www.se-201-24.lab port 4443 after 0 ms: Couldn't connect to server
```

DNS повернув адресу `10.53.0.80`, але підключитися до порту 4443 не вдалося (`Connection refused`). До встановлення TLS-з’єднання справа не дійшла.

**Команда (21:20:26.598+03:00):**

```bash
curl -v http://www.se-201-24.lab/orders/../search
```

```text
server: web-a
Host: www.se-201-24.lab
request URI: /search
path: /search
query: 
client: 10.53.1.1
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host www.se-201-24.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.se-201-24.lab (10.53.0.80) port 80
> GET /search HTTP/1.1
> Host: www.se-201-24.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Sun, 13 Dec 2026 18:20:26 GMT
< Content-Type: text/plain
< Content-Length: 99
< Connection: keep-alive
< 
{ [99 bytes data]

100    99  100    99    0     0   104k      0 --:--:-- --:--:-- --:--:-- 99000
* Connection #0 to host www.se-201-24.lab left intact
```

**Команда (21:20:26.892+03:00):**

```bash
curl -v --path-as-is http://www.se-201-24.lab/orders/../search
```

```text
server: web-a
Host: www.se-201-24.lab
request URI: /orders/../search
path: /search
query: 
client: 10.53.1.1
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host www.se-201-24.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.se-201-24.lab (10.53.0.80) port 80
> GET /orders/../search HTTP/1.1
> Host: www.se-201-24.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Sun, 13 Dec 2026 18:20:27 GMT
< Content-Type: text/plain
< Content-Length: 109
< Connection: keep-alive
< 
{ [109 bytes data]

100   109  100   109    0     0   101k      0 --:--:-- --:--:-- --:--:--  106k
* Connection #0 to host www.se-201-24.lab left intact
```

| Запит | request URI, отриманий сервером | path, отриманий сервером |
|---|---|---|
| звичайний | /search | /search |
| --path-as-is | /orders/../search | /search |

Звичайний `curl` замінює `/orders/../search` на `/search` ще до надсилання запиту. Параметр `--path-as-is` залишає початковий URI, але nginx усе одно нормалізує шлях. Через це значення request URI і path відрізняються.

## Завдання 2. Проходження ієрархії вручну

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 | NOERROR | qr | 0 | NS lab → ns1.nic.lab | A ns1.nic.lab → 10.53.0.3; OPT |
| 10.53.0.3 | NOERROR | qr | 0 | NS se-201-24.lab → ns.se-201-24.lab | A ns.se-201-24.lab → 10.53.1.1; OPT |
| 10.53.1.1 | NOERROR | qr aa | A ns → 10.53.1.1 | NS власної зони | лише OPT |

OPT є EDNS-псевдозаписом: у лічильнику ADDITIONAL враховується, хоча не є звичайним A/NS-записом.

**Команда (21:20:17.987+03:00):**

```bash
dig @10.53.0.2 ns.se-201-24.lab A +norec
```

```text

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.2 ns.se-201-24.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15844
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 80217ff0940b36fd010000006b1ee1e228613475b28f21f5 (good)
;; QUESTION SECTION:
;ns.se-201-24.lab.		IN	A

;; AUTHORITY SECTION:
lab.			172800	IN	NS	ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.		172800	IN	A	10.53.0.3

;; Query time: 79 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Sun Dec 13 18:20:18 UTC 2026
;; MSG SIZE  rcvd: 117

```

**Команда (21:20:18.399+03:00):**

```bash
dig @10.53.0.3 ns.se-201-24.lab A +norec
```

```text

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 ns.se-201-24.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 28823
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 9d48ea1cdf783285010000006b1ee1e2398c5dfbe4e93add (good)
;; QUESTION SECTION:
;ns.se-201-24.lab.		IN	A

;; AUTHORITY SECTION:
se-201-24.lab.		3600	IN	NS	ns.se-201-24.lab.

;; ADDITIONAL SECTION:
ns.se-201-24.lab.	3600	IN	A	10.53.1.1

;; Query time: 79 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Sun Dec 13 18:20:18 UTC 2026
;; MSG SIZE  rcvd: 103

```

**Команда (21:20:18.794+03:00):**

```bash
dig @10.53.1.1 ns.se-201-24.lab A +norec
```

```text

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 ns.se-201-24.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 24342
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 9c3d88c26a8928f7010000006b1ee1e32d8a8db248060b21 (good)
;; QUESTION SECTION:
;ns.se-201-24.lab.		IN	A

;; ANSWER SECTION:
ns.se-201-24.lab.	90	IN	A	10.53.1.1

;; AUTHORITY SECTION:
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.

;; Query time: 3 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:19 UTC 2026
;; MSG SIZE  rcvd: 103

```

**Команда (21:20:19.097+03:00):**

```bash
dig ns.se-201-24.lab A +trace
```

```text

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.se-201-24.lab A +trace
;; global options: +cmd
.			86397	IN	NS	a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms

lab.			172800	IN	NS	ns1.nic.lab.
;; Received 117 bytes from 10.53.0.2#53(a.root-servers.net) in 79 ms

se-201-24.lab.		3600	IN	NS	ns.se-201-24.lab.
;; Received 103 bytes from 10.53.0.3#53(ns1.nic.lab) in 39 ms

ns.se-201-24.lab.	90	IN	A	10.53.1.1
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
;; Received 103 bytes from 10.53.1.1#53(ns.se-201-24.lab) in 0 ms

```

`+trace` підтвердив той самий ланцюжок: root `10.53.0.2` → TLD `10.53.0.3` → власний сервер `10.53.1.1`.

| Запит NS | TTL NS | aa | Секція |
|---|---|---|---|
| до 10.53.0.3 | 3600 | ні | AUTHORITY |
| до 10.53.1.1 | 90 | так | ANSWER |

**Команда (21:20:19.596+03:00):**

```bash
dig @10.53.0.3 se-201-24.lab NS +norec
```

```text

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 se-201-24.lab NS +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 46657
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 611632c4a7605d39010000006b1ee1e341453197022f1391 (good)
;; QUESTION SECTION:
;se-201-24.lab.			IN	NS

;; AUTHORITY SECTION:
se-201-24.lab.		3600	IN	NS	ns.se-201-24.lab.

;; ADDITIONAL SECTION:
ns.se-201-24.lab.	3600	IN	A	10.53.1.1

;; Query time: 39 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Sun Dec 13 18:20:19 UTC 2026
;; MSG SIZE  rcvd: 103

```

**Команда (21:20:19.953+03:00):**

```bash
dig @10.53.1.1 se-201-24.lab NS +norec
```

```text

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 se-201-24.lab NS +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 61264
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 1c80728dbd0ac671010000006b1ee1e4a04f410c867ed1d2 (good)
;; QUESTION SECTION:
;se-201-24.lab.			IN	NS

;; ANSWER SECTION:
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.

;; ADDITIONAL SECTION:
ns.se-201-24.lab.	90	IN	A	10.53.1.1

;; Query time: 3 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:20 UTC 2026
;; MSG SIZE  rcvd: 103

```

1. Root і TLD не повертають кінцевий A-запис. Натомість у AUTHORITY є NS, а в ADDITIONAL — адреса сервера, до якого потрібно звернутися далі. Прапорець `aa` відсутній.
2. A-запис у відповіді TLD — це glue-запис. Він потрібен, щоб отримати адресу NS усередині делегованої зони без циклічної залежності.
3. Відповідь власного сервера є авторитативною (`aa`). TTL запису делегування в батьківській зоні та TTL NS у власній зоні налаштовуються окремо, тому вони різні: 3600 і 90 с.

## Завдання 3. Заповнення власної зони

**Команда (21:20:20.266+03:00):**

```bash
named-checkzone se-201-24.lab /lab/zone/se-201-24.lab.zone && rndc reload se-201-24.lab
```

```text
zone se-201-24.lab/IN: loaded serial 2026121302
OK
zone reload queued

```

| Запис | status | aa | Значення ANSWER | TTL | Картка |
|---|---|---|---|---|---|
| www A | NOERROR | так | 10.53.0.80 | 90 | так |
| docs CNAME | NOERROR | так | www.se-201-24.lab. | 90 | так |
| mail A | NOERROR | так | 10.53.0.80 | 90 | так |
| @ MX | NOERROR | так | 30 mail.se-201-24.lab. | 90 | так |
| @ TXT | NOERROR | так | lab-token=5b301a5b | 90 | так |
| edge A | NOERROR | так | 10.53.0.81 | 20 | так |

**Команда (21:20:21.603+03:00):**

```bash
dig @10.53.1.1 www.se-201-24.lab A +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 50690
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
www.se-201-24.lab.	90	IN	A	10.53.0.80
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:21 UTC 2026

```

**Команда (21:20:21.908+03:00):**

```bash
dig @10.53.1.1 docs.se-201-24.lab CNAME +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15383
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
docs.se-201-24.lab.	90	IN	CNAME	www.se-201-24.lab.
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 4 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:22 UTC 2026

```

**Команда (21:20:22.221+03:00):**

```bash
dig @10.53.1.1 mail.se-201-24.lab A +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 60349
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
mail.se-201-24.lab.	90	IN	A	10.53.0.80
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:22 UTC 2026

```

**Команда (21:20:22.520+03:00):**

```bash
dig @10.53.1.1 se-201-24.lab MX +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 53828
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3
se-201-24.lab.		90	IN	MX	30 mail.se-201-24.lab.
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
mail.se-201-24.lab.	90	IN	A	10.53.0.80
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:22 UTC 2026

```

**Команда (21:20:22.825+03:00):**

```bash
dig @10.53.1.1 se-201-24.lab TXT +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30949
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
se-201-24.lab.		90	IN	TXT	"lab-token=5b301a5b"
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:23 UTC 2026

```

**Команда (21:20:23.128+03:00):**

```bash
dig @10.53.1.1 edge.se-201-24.lab A +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 43655
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
edge.se-201-24.lab.	20	IN	A	10.53.0.81
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:23 UTC 2026

```

### Порівняння резолвера і власного сервера

| Запит | flags | ANSWER | AUTHORITY | ADDITIONAL | TTL ANSWER |
|---|---|---|---|---|---|
| docs A через resolver-a | qr rd ra | 2: CNAME, A | 0 | 1: OPT | 90, 90 |
| docs A через auth | qr aa | 2: CNAME, A | 1: NS | 2: A ns, OPT | 90, 90 |
| MX через resolver-a | qr rd ra | 1: MX | 0 | 1: OPT | 90 |
| MX через auth | qr aa | 1: MX | 1: NS | 3: A mail, A ns, OPT | 90 |

У відповіді резолвера є прапорці `rd` і `ra`, а у відповіді власного сервера — `aa`. BIND також повернув додаткові записи NS та A, яких у відповіді Unbound не було. TTL обох відповідей становив 90 с, оскільки запити виконувалися майже одночасно.

**Команда (21:20:23.442+03:00):**

```bash
dig docs.se-201-24.lab A
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 22767
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
docs.se-201-24.lab.	90	IN	CNAME	www.se-201-24.lab.
www.se-201-24.lab.	90	IN	A	10.53.0.80
;; Query time: 3 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:20:23 UTC 2026

```

**Команда (21:20:23.748+03:00):**

```bash
dig @10.53.1.1 docs.se-201-24.lab A +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 33854
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2
docs.se-201-24.lab.	90	IN	CNAME	www.se-201-24.lab.
www.se-201-24.lab.	90	IN	A	10.53.0.80
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:24 UTC 2026

```

**Команда (21:20:24.051+03:00):**

```bash
dig se-201-24.lab MX
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 6934
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
se-201-24.lab.		90	IN	MX	30 mail.se-201-24.lab.
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:20:24 UTC 2026

```

**Команда (21:20:24.374+03:00):**

```bash
dig @10.53.1.1 se-201-24.lab MX +norec
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36809
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3
se-201-24.lab.		90	IN	MX	30 mail.se-201-24.lab.
se-201-24.lab.		90	IN	NS	ns.se-201-24.lab.
mail.se-201-24.lab.	90	IN	A	10.53.0.80
ns.se-201-24.lab.	90	IN	A	10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:20:24 UTC 2026

```

### Перевірка помилкового CNAME для @

Для перевірки до зони тимчасово додано `@ IN CNAME www`. Після `named-checkzone` помилковий запис видалено. Зону з помилкою не завантажено.

**Команда (21:20:24.694+03:00):**

```bash
named-checkzone se-201-24.lab /lab/zone/se-201-24.lab.zone
```

```text
dns_master_load: /lab/zone/se-201-24.lab.zone:23: se-201-24.lab: CNAME and other data
zone se-201-24.lab/IN: loading from master file /lab/zone/se-201-24.lab.zone failed: CNAME and other data
zone se-201-24.lab/IN: not loaded due to errors.

```

1. TTL запису SOA становить 45 с, а `edge` — 20 с. Решта записів використовує загальне значення `$TTL 90`. Параметр SOA minimum (60 с) використовується для негативного кешування.
2. Запит `docs A` повертає два записи: CNAME та A цільового імені. Запит `docs CNAME` повертає тільки CNAME.
3. CNAME не можна додати до імені, для якого вже існують інші записи. У корені зони (`@`) уже є SOA, NS, MX і TXT, тому BIND видав помилку `CNAME and other data`.

## Завдання 4. TTL і видимість змін

**Очікуваний результат (21:20:27.203 +03:00):** нова IP-адреса з’явиться після завершення залишкового TTL (R). Після перезавантаження зони затримка становитиме `max(0, R - (t_reload - t_R))`, але не більше приблизно 90 с плюс час між перевірками (2 с) і час самого запиту.

**Команда (21:20:27.205+03:00):**

```bash
date +%T; dig www.se-201-24.lab +noall +answer; sleep 5; date +%T; dig www.se-201-24.lab +noall +answer
```

```text
18:20:27
www.se-201-24.lab.	86	IN	A	10.53.0.80
18:20:32
www.se-201-24.lab.	81	IN	A	10.53.0.80

```

**Команда (21:20:32.531+03:00):**

```bash
date +%T; dig @10.53.1.1 www.se-201-24.lab +norec +short
```

```text
18:20:32
10.53.0.80

```

**Команда (21:20:32.861+03:00):**

```bash
date +%T; dig www.se-201-24.lab +noall +answer
```

```text
18:20:33
www.se-201-24.lab.	80	IN	A	10.53.0.80

```

**Команда (21:20:33.176+03:00):**

```bash
named-checkzone se-201-24.lab /lab/zone/se-201-24.lab.zone && rndc reload se-201-24.lab
```

```text
zone se-201-24.lab/IN: loaded serial 2026121303
OK
zone reload queued

```

**Команда (21:20:33.500+03:00):**

```bash
date +%T; dig @10.53.1.1 www.se-201-24.lab +norec +short
```

```text
18:20:33
10.53.0.81

```

**Команда (21:20:33.814+03:00):**

```bash
for i in $(seq 1 60); do a=$(dig +short www.se-201-24.lab); echo "$(date +%T) $a"; [ "$a" = 10.53.0.81 ] && break; sleep 2; done
```

```text
18:20:34 10.53.0.80
18:20:36 10.53.0.80
18:20:38 10.53.0.80
18:20:40 10.53.0.80
18:20:42 10.53.0.80
18:20:44 10.53.0.80
18:20:46 10.53.0.80
18:20:48 10.53.0.80
18:20:50 10.53.0.80
18:20:52 10.53.0.80
18:20:54 10.53.0.80
18:20:56 10.53.0.80
18:20:58 10.53.0.80
18:21:00 10.53.0.80
18:21:02 10.53.0.80
18:21:04 10.53.0.80
18:21:06 10.53.0.80
18:21:08 10.53.0.80
18:21:10 10.53.0.80
18:21:12 10.53.0.80
18:21:14 10.53.0.80
18:21:16 10.53.0.80
18:21:18 10.53.0.80
18:21:20 10.53.0.80
18:21:22 10.53.0.80
18:21:24 10.53.0.80
18:21:26 10.53.0.80
18:21:28 10.53.0.80
18:21:30 10.53.0.80
18:21:32 10.53.0.80
18:21:34 10.53.0.80
18:21:36 10.53.0.80
18:21:38 10.53.0.80
18:21:40 10.53.0.80
18:21:42 10.53.0.80
18:21:44 10.53.0.80
18:21:46 10.53.0.80
18:21:48 10.53.0.80
18:21:50 10.53.0.80
18:21:52 10.53.0.80
18:21:54 10.53.0.81

```

**Команда (21:21:54.572+03:00):**

```bash
curl http://www.se-201-24.lab/
```

```text
server: web-b
Host: www.se-201-24.lab
request URI: /
path: /
query: 
client: 10.53.1.1
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100    87  100    87    0     0  91966      0 --:--:-- --:--:-- --:--:-- 87000
```

### Результат

За 5 с TTL зменшився з 86 до 81. Перед перезавантаженням зони залишалося 80 с (18:20:32.861 UTC — час запуску команди). Після reload авторитативний сервер одразу повернув нову адресу `10.53.0.81`, тоді як резолвер продовжував повертати стару `10.53.0.80`.

| Час завершення reload, UTC | Очікуване закінчення кешу, UTC | Перша спостережена нова адреса, UTC | Затримка від reload |
|---|---|---|---|
| 18:20:33.498 | приблизно 18:21:52 | 18:21:54 | приблизно 80.5 с |

Формула: `t_new ≈ t_R + R`, а затримка після reload `max(0, R - (t_reload - t_R))`. Після зміни HTTP-відповідь містила `server: web-b`.

1. Невелика різниця між прогнозом і результатом пояснюється округленням TTL, часом виконання команд і тим, що запити повторювалися раз на 2 с.
2. Максимальна затримка оновлення кешу — близько 90 с, якщо старий запис потрапив у кеш прямо перед зміною. Час першої успішної перевірки також залежить від інтервалу між запитами.
3. Якщо TTL становить 86400 с, перед перенесенням сервісу його варто зменшити, зачекати 24 години й лише тоді змінити адресу. На перехідний період бажано залишити доступними обидві адреси.

## Завдання 5. Негативне кешування

**Очікуваний результат (21:21:54.887 +03:00):** негативний TTL дорівнює `min(45, 60) = 45 с`. Навіть після додавання запису резолвер ще приблизно 45 с від першого NXDOMAIN повертатиме стару відповідь.

**Команда (21:21:54.893+03:00):**

```bash
date +%T; dig @10.53.1.1 new-fyoxr.se-201-24.lab +norec
```

```text
18:21:55

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 new-fyoxr.se-201-24.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 46170
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 08a5e6ec254595cc010000006b1ee243871b7cc1061157f2 (good)
;; QUESTION SECTION:
;new-fyoxr.se-201-24.lab.	IN	A

;; AUTHORITY SECTION:
se-201-24.lab.		45	IN	SOA	ns.se-201-24.lab. admin.se-201-24.lab. 2026121303 3600 600 86400 60

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 18:21:55 UTC 2026
;; MSG SIZE  rcvd: 125

```

**Команда (21:21:55.204+03:00):**

```bash
date +%T; dig new-fyoxr.se-201-24.lab
```

```text
18:21:55

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> new-fyoxr.se-201-24.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 25404
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;new-fyoxr.se-201-24.lab.	IN	A

;; AUTHORITY SECTION:
se-201-24.lab.		44	IN	SOA	ns.se-201-24.lab. admin.se-201-24.lab. 2026121303 3600 600 86400 60

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:21:55 UTC 2026
;; MSG SIZE  rcvd: 97

```

**Команда (21:21:55.506+03:00):**

```bash
named-checkzone se-201-24.lab /lab/zone/se-201-24.lab.zone && rndc reload se-201-24.lab
```

```text
zone se-201-24.lab/IN: loaded serial 2026121304
OK
zone reload queued

```

**Команда (21:21:55.835+03:00):**

```bash
date +%T; dig @10.53.1.1 new-fyoxr.se-201-24.lab +norec +short
```

```text
18:21:56
10.53.0.80

```

**Команда (21:21:56.150+03:00):**

```bash
for i in $(seq 1 40); do s=$(dig new-fyoxr.se-201-24.lab +noall +comments | grep -o "status: [A-Z]*"); echo "$(date +%T) $s"; [ "$s" = "status: NOERROR" ] && break; sleep 2; done
```

```text
18:21:56 status: NXDOMAIN
18:21:58 status: NXDOMAIN
18:22:00 status: NXDOMAIN
18:22:02 status: NXDOMAIN
18:22:04 status: NXDOMAIN
18:22:06 status: NXDOMAIN
18:22:08 status: NXDOMAIN
18:22:10 status: NXDOMAIN
18:22:12 status: NXDOMAIN
18:22:14 status: NXDOMAIN
18:22:16 status: NXDOMAIN
18:22:18 status: NXDOMAIN
18:22:20 status: NXDOMAIN
18:22:22 status: NXDOMAIN
18:22:24 status: NXDOMAIN
18:22:26 status: NXDOMAIN
18:22:28 status: NXDOMAIN
18:22:30 status: NXDOMAIN
18:22:32 status: NXDOMAIN
18:22:34 status: NXDOMAIN
18:22:36 status: NXDOMAIN
18:22:38 status: NXDOMAIN
18:22:40 status: NOERROR

```

| Негативний запит, UTC | Reload/створення запису, UTC | Перший NOERROR через resolver-a, UTC | Прогноз |
|---|---|---|---|
| 18:21:55.204 | 18:21:55.833 | 18:22:40 | 45 с від кешування NXDOMAIN |

До додавання запису авторитативний сервер повертав NXDOMAIN, а після reload — `10.53.0.80`. Через резолвер новий запис став доступним лише о 18:22:40 UTC. Ім’я `new-fyoxr` до досліду не запитувалося через резолвер, тому повтор із `new2` не знадобився.

1. Відсутній запис не має власного TTL. Час негативного кешування визначається за SOA: `min(45, 60) = 45 с` (RFC 2308).
2. Авторитативний сервер повернув SOA з TTL 45 с, а резолвер — 44 с, бо частина часу кешування вже минула. У цьому варіанті TTL SOA менший за SOA minimum, тому використовується саме він.
3. Якщо ім’я перевірити до його створення, резолвер може ще деякий час повертати NXDOMAIN. Тому потрібно враховувати негативний TTL або перевіряти наявність запису напряму на авторитативному сервері.

## Завдання 6. Затримка пошуку імені

**Очікуваний результат (21:22:40.694 +03:00):** у випадку A запит піде до власного сервера, B — до TLD, C — до root, D після перезапуску — до root, TLD та власного сервера. Повторні запити мають бути швидшими завдяки кешу. Порівнюється час DNS-запиту, а не запуску `docker exec`.

**Команда (21:22:40.696+03:00):**

```bash
A=y$RANDOM.se-201-24.lab; B=x$RANDOM.lab; C=x$RANDOM.zz$RANDOM; for n in "$A" "$B" "$C"; do echo "$n"; dig "$n"; dig "$n"; done
```

```text
y18838.se-201-24.lab
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 42343
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
se-201-24.lab.		45	IN	SOA	ns.se-201-24.lab. admin.se-201-24.lab. 2026121304 3600 600 86400 60
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:41 UTC 2026
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 962
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
se-201-24.lab.		45	IN	SOA	ns.se-201-24.lab. admin.se-201-24.lab. 2026121304 3600 600 86400 60
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:41 UTC 2026
x1995.lab
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 10978
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
lab.			60	IN	SOA	ns1.nic.lab. hostmaster.nic.lab. 1797185887 1800 900 604800 60
;; Query time: 43 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:41 UTC 2026
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 44627
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
lab.			60	IN	SOA	ns1.nic.lab. hostmaster.nic.lab. 1797185887 1800 900 604800 60
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:41 UTC 2026
x6088.zz27761
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 56388
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
.			60	IN	SOA	a.root-servers.net. hostmaster.nic.lab. 1797185887 1800 900 604800 60
;; Query time: 79 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:41 UTC 2026
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 11104
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
.			60	IN	SOA	a.root-servers.net. hostmaster.nic.lab. 1797185887 1800 900 604800 60
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:41 UTC 2026

```

**Команда (21:22:47.731+03:00):**

```bash
dig www.se-201-24.lab; dig www.se-201-24.lab
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 25284
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
www.se-201-24.lab.	90	IN	A	10.53.0.81
;; Query time: 283 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:48 UTC 2026
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 34781
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
www.se-201-24.lab.	90	IN	A	10.53.0.81
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 13 18:22:48 UTC 2026

```

**Команда (21:22:54.780+03:00):**

```bash
curl -so /dev/null -w '%{time_namelookup}\n' http://www.se-201-24.lab/
```

```text
0.402476

```

| Ім’я | Перший запит, мс | Повторний, мс | Звернення для першого / повторного |
|---|---|---|---|
| A: нове ім’я у власній зоні | 0 | 0 | власний auth / кеш |
| B: нове ім’я у lab. | 43 | 0 | TLD / кеш |
| C: неіснуючий TLD | 79 | 0 | root / кеш |
| D: www після restart | 283 | 0 | root, TLD, auth / кеш |

За методичкою resolver-a перезапущено двічі: перед вимірюванням D і перед `curl`. Це потрібно, щоб обидва вимірювання починалися з порожнього кешу. Після кожного перезапуску витримано 5 с. Значення `curl time_namelookup` наведено в секундах.

### Журнали для звіряння ланцюжка

**Команда (21:22:41.195+03:00):**

```bash
tail -n 30 /var/log/named/queries.log
```

```text
13-Dec-2026 18:19:01.376 client @0x74dc3c002f38 10.53.0.53#56085 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:01.460 client @0x74dc54001ee8 10.53.0.53#54005 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:01.540 client @0x74dc44000e98 10.53.0.53#37880 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:02.168 client @0x74dc58000e98 10.53.0.54#17521 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:02.252 client @0x74dc60001fa8 10.53.0.54#51262 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:02.328 client @0x74dc34000e98 10.53.0.54#57388 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:16.864 client @0x71832c000e98 10.53.0.53#43061 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:16.944 client @0x718348000e98 10.53.0.53#54728 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.024 client @0x718334000e98 10.53.0.53#45729 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.652 client @0x718344004488 10.53.0.54#43246 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.732 client @0x718348000e98 10.53.0.54#30093 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.812 client @0x71834c000e98 10.53.0.54#22570 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:18.308 client @0x71835c120718 10.53.1.1#49904 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)K (10.53.0.2)
13-Dec-2026 18:20:19.424 client @0x718344004488 10.53.1.1#53962 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DK (10.53.0.2)
13-Dec-2026 18:22:41.096 client @0x718348000e98 10.53.0.53#32581 (x6088.zz27761): query: x6088.zz27761 IN A -E(0)DC (10.53.0.2)

```

**Команда (21:22:41.507+03:00):**

```bash
tail -n 30 /var/log/named/queries.log
```

```text
13-Dec-2026 18:19:01.660 client @0x7095f80060c8 10.53.0.53#11875 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:19:02.452 client @0x709608001ee8 10.53.0.54#39982 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:17.144 client @0x728a5c001ee8 10.53.0.53#8623 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:17.932 client @0x728a34000e98 10.53.0.54#46481 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:18.744 client @0x728a30000e98 10.53.1.1#50014 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)K (10.53.0.3)
13-Dec-2026 18:20:19.504 client @0x728a4c001a98 10.53.0.53#43226 (ns1.nic.lab): query: ns1.nic.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:19.544 client @0x728a58001fa8 10.53.1.1#39694 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DK (10.53.0.3)
13-Dec-2026 18:20:19.904 client @0x728a58001fa8 10.53.1.1#42229 (se-201-24.lab): query: se-201-24.lab IN NS -E(0)K (10.53.0.3)
13-Dec-2026 18:21:54.516 client @0x728a64120f58 10.53.0.53#25953 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:22:41.040 client @0x728a44000e98 10.53.0.53#61701 (x1995.lab): query: x1995.lab IN A -E(0)DC (10.53.0.3)

```

**Команда (21:22:41.810+03:00):**

```bash
tail -n 30 /var/log/named/queries.log
```

```text
13-Dec-2026 18:19:02.492 client @0x738ff4000e98 10.53.0.54#51269 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:16.376 client @0x721654000e98 10.53.0.2#54767 (se-201-24.lab): query: se-201-24.lab IN SOA -E(0)K (10.53.1.1)
13-Dec-2026 18:20:17.188 client @0x7216500060b8 10.53.0.53#15380 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:17.972 client @0x7216741206f8 10.53.0.54#6573 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:19.088 client @0x721658000e98 10.53.1.1#39691 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:19.584 client @0x721658000e98 10.53.1.1#59848 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DK (10.53.1.1)
13-Dec-2026 18:20:20.248 client @0x721640000e98 10.53.1.1#44436 (se-201-24.lab): query: se-201-24.lab IN NS -E(0)K (10.53.1.1)
13-Dec-2026 18:20:21.896 client @0x72166c001ee8 10.53.1.1#47678 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:22.212 client @0x721648000e98 10.53.1.1#44841 (docs.se-201-24.lab): query: docs.se-201-24.lab IN CNAME -E(0)K (10.53.1.1)
13-Dec-2026 18:20:22.512 client @0x721640000e98 10.53.1.1#47606 (mail.se-201-24.lab): query: mail.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:22.816 client @0x7216500060b8 10.53.1.1#55522 (se-201-24.lab): query: se-201-24.lab IN MX -E(0)K (10.53.1.1)
13-Dec-2026 18:20:23.120 client @0x7216500060b8 10.53.1.1#52654 (se-201-24.lab): query: se-201-24.lab IN TXT -E(0)K (10.53.1.1)
13-Dec-2026 18:20:23.432 client @0x72166c001ee8 10.53.1.1#60693 (edge.se-201-24.lab): query: edge.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:23.736 client @0x721640000e98 10.53.0.53#44889 (docs.se-201-24.lab): query: docs.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:23.736 client @0x72164c000e98 10.53.0.53#45562 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:24.040 client @0x721670000e98 10.53.1.1#37074 (docs.se-201-24.lab): query: docs.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:24.352 client @0x72164c000e98 10.53.0.53#50535 (se-201-24.lab): query: se-201-24.lab IN MX -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:24.680 client @0x721668008b38 10.53.1.1#45148 (se-201-24.lab): query: se-201-24.lab IN MX -E(0)K (10.53.1.1)
13-Dec-2026 18:20:25.308 client @0x721648000e98 10.53.0.53#10134 (www.se-201-24.lab): query: www.se-201-24.lab IN AAAA -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:25.920 client @0x721654000e98 10.53.0.53#48401 (edge.se-201-24.lab): query: edge.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:25.920 client @0x721668008b38 10.53.0.53#53776 (edge.se-201-24.lab): query: edge.se-201-24.lab IN AAAA -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:32.852 client @0x721654000e98 10.53.1.1#36085 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:33.804 client @0x721658000e98 10.53.1.1#53405 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:21:54.556 client @0x721648000e98 10.53.0.53#46224 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:21:54.876 client @0x721654000e98 10.53.0.53#29970 (www.se-201-24.lab): query: www.se-201-24.lab IN AAAA -E(0)DC (10.53.1.1)
13-Dec-2026 18:21:55.196 client @0x721654000e98 10.53.1.1#40432 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:21:55.496 client @0x72164c000e98 10.53.0.53#39284 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:21:56.140 client @0x72164c000e98 10.53.1.1#40791 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:22:40.680 client @0x72164c000e98 10.53.0.53#34312 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:22:41.016 client @0x721640000e98 10.53.0.53#23316 (y18838.se-201-24.lab): query: y18838.se-201-24.lab IN A -E(0)DC (10.53.1.1)

```

**Команда (21:22:48.336+03:00):**

```bash
tail -n 30 /var/log/named/queries.log
```

```text
13-Dec-2026 18:19:01.376 client @0x74dc3c002f38 10.53.0.53#56085 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:01.460 client @0x74dc54001ee8 10.53.0.53#54005 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:01.540 client @0x74dc44000e98 10.53.0.53#37880 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:02.168 client @0x74dc58000e98 10.53.0.54#17521 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:02.252 client @0x74dc60001fa8 10.53.0.54#51262 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:19:02.328 client @0x74dc34000e98 10.53.0.54#57388 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:16.864 client @0x71832c000e98 10.53.0.53#43061 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:16.944 client @0x718348000e98 10.53.0.53#54728 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.024 client @0x718334000e98 10.53.0.53#45729 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.652 client @0x718344004488 10.53.0.54#43246 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.732 client @0x718348000e98 10.53.0.54#30093 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:17.812 client @0x71834c000e98 10.53.0.54#22570 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:20:18.308 client @0x71835c120718 10.53.1.1#49904 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)K (10.53.0.2)
13-Dec-2026 18:20:19.424 client @0x718344004488 10.53.1.1#53962 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DK (10.53.0.2)
13-Dec-2026 18:22:41.096 client @0x718348000e98 10.53.0.53#32581 (x6088.zz27761): query: x6088.zz27761 IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:22:48.036 client @0x718348000e98 10.53.0.53#30467 (.): query: . IN NS -E(0)DC (10.53.0.2)
13-Dec-2026 18:22:48.116 client @0x718338000e98 10.53.0.53#60853 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
13-Dec-2026 18:22:48.200 client @0x718348000e98 10.53.0.53#29621 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.0.2)

```

**Команда (21:22:48.638+03:00):**

```bash
tail -n 30 /var/log/named/queries.log
```

```text
13-Dec-2026 18:19:01.660 client @0x7095f80060c8 10.53.0.53#11875 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:19:02.452 client @0x709608001ee8 10.53.0.54#39982 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:17.144 client @0x728a5c001ee8 10.53.0.53#8623 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:17.932 client @0x728a34000e98 10.53.0.54#46481 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:18.744 client @0x728a30000e98 10.53.1.1#50014 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)K (10.53.0.3)
13-Dec-2026 18:20:19.504 client @0x728a4c001a98 10.53.0.53#43226 (ns1.nic.lab): query: ns1.nic.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:20:19.544 client @0x728a58001fa8 10.53.1.1#39694 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DK (10.53.0.3)
13-Dec-2026 18:20:19.904 client @0x728a58001fa8 10.53.1.1#42229 (se-201-24.lab): query: se-201-24.lab IN NS -E(0)K (10.53.0.3)
13-Dec-2026 18:21:54.516 client @0x728a64120f58 10.53.0.53#25953 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:22:41.040 client @0x728a44000e98 10.53.0.53#61701 (x1995.lab): query: x1995.lab IN A -E(0)DC (10.53.0.3)
13-Dec-2026 18:22:48.280 client @0x728a40000e98 10.53.0.53#51423 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.0.3)

```

**Команда (21:22:48.922+03:00):**

```bash
tail -n 30 /var/log/named/queries.log
```

```text
13-Dec-2026 18:20:16.376 client @0x721654000e98 10.53.0.2#54767 (se-201-24.lab): query: se-201-24.lab IN SOA -E(0)K (10.53.1.1)
13-Dec-2026 18:20:17.188 client @0x7216500060b8 10.53.0.53#15380 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:17.972 client @0x7216741206f8 10.53.0.54#6573 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:19.088 client @0x721658000e98 10.53.1.1#39691 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:19.584 client @0x721658000e98 10.53.1.1#59848 (ns.se-201-24.lab): query: ns.se-201-24.lab IN A -E(0)DK (10.53.1.1)
13-Dec-2026 18:20:20.248 client @0x721640000e98 10.53.1.1#44436 (se-201-24.lab): query: se-201-24.lab IN NS -E(0)K (10.53.1.1)
13-Dec-2026 18:20:21.896 client @0x72166c001ee8 10.53.1.1#47678 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:22.212 client @0x721648000e98 10.53.1.1#44841 (docs.se-201-24.lab): query: docs.se-201-24.lab IN CNAME -E(0)K (10.53.1.1)
13-Dec-2026 18:20:22.512 client @0x721640000e98 10.53.1.1#47606 (mail.se-201-24.lab): query: mail.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:22.816 client @0x7216500060b8 10.53.1.1#55522 (se-201-24.lab): query: se-201-24.lab IN MX -E(0)K (10.53.1.1)
13-Dec-2026 18:20:23.120 client @0x7216500060b8 10.53.1.1#52654 (se-201-24.lab): query: se-201-24.lab IN TXT -E(0)K (10.53.1.1)
13-Dec-2026 18:20:23.432 client @0x72166c001ee8 10.53.1.1#60693 (edge.se-201-24.lab): query: edge.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:23.736 client @0x721640000e98 10.53.0.53#44889 (docs.se-201-24.lab): query: docs.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:23.736 client @0x72164c000e98 10.53.0.53#45562 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:24.040 client @0x721670000e98 10.53.1.1#37074 (docs.se-201-24.lab): query: docs.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:24.352 client @0x72164c000e98 10.53.0.53#50535 (se-201-24.lab): query: se-201-24.lab IN MX -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:24.680 client @0x721668008b38 10.53.1.1#45148 (se-201-24.lab): query: se-201-24.lab IN MX -E(0)K (10.53.1.1)
13-Dec-2026 18:20:25.308 client @0x721648000e98 10.53.0.53#10134 (www.se-201-24.lab): query: www.se-201-24.lab IN AAAA -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:25.920 client @0x721654000e98 10.53.0.53#48401 (edge.se-201-24.lab): query: edge.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:25.920 client @0x721668008b38 10.53.0.53#53776 (edge.se-201-24.lab): query: edge.se-201-24.lab IN AAAA -E(0)DC (10.53.1.1)
13-Dec-2026 18:20:32.852 client @0x721654000e98 10.53.1.1#36085 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:20:33.804 client @0x721658000e98 10.53.1.1#53405 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:21:54.556 client @0x721648000e98 10.53.0.53#46224 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:21:54.876 client @0x721654000e98 10.53.0.53#29970 (www.se-201-24.lab): query: www.se-201-24.lab IN AAAA -E(0)DC (10.53.1.1)
13-Dec-2026 18:21:55.196 client @0x721654000e98 10.53.1.1#40432 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:21:55.496 client @0x72164c000e98 10.53.0.53#39284 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:21:56.140 client @0x72164c000e98 10.53.1.1#40791 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)K (10.53.1.1)
13-Dec-2026 18:22:40.680 client @0x72164c000e98 10.53.0.53#34312 (new-fyoxr.se-201-24.lab): query: new-fyoxr.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:22:41.016 client @0x721640000e98 10.53.0.53#23316 (y18838.se-201-24.lab): query: y18838.se-201-24.lab IN A -E(0)DC (10.53.1.1)
13-Dec-2026 18:22:48.320 client @0x72165c000e98 10.53.0.53#46893 (www.se-201-24.lab): query: www.se-201-24.lab IN A -E(0)DC (10.53.1.1)

```

1. Запит A до власного сервера зайняв близько 0 мс (з округленням), B до TLD — 43 мс, C до root — 79 мс. Після очищення кешу запит D зайняв 283 мс. За журналом root отримав три запити: `. NS`, `a.root-servers.net A` і `www.se-201-24.lab A`. Це пояснює результат: `3 × 80 + 40 ≈ 280 мс`. Час пошуку через curl становив 0.402476 с, оскільки він також враховує A/AAAA-запити та роботу системного резолвера.
2. Для нового імені не завжди потрібен повний пошук від root. Резолвер уже може мати в кеші адресу авторитативного сервера та інформацію про делегування зони.
3. Якщо сторінка використовує ресурси з п’яти різних доменів, можуть знадобитися кілька DNS-пошуків. Загальний час залежатиме від кешу та того, чи виконуються запити паралельно.

## Завдання 7. Інцидент: зупинка власного сервера

**Очікуваний результат (21:22:55.480 +03:00):** після завершення TTL у 20 с resolver-a не зможе отримати свіжу адресу і поверне SERVFAIL або timeout. Resolver-b має повернути стару адресу `10.53.0.81` приблизно через 1,8 с із коротким TTL. Повторний запит до resolver-a може бути швидшим через кешування помилки.

**Команда (21:22:55.482+03:00):**

```bash
date +%T; dig @10.53.0.53 edge.se-201-24.lab +noall +answer; dig @10.53.0.54 edge.se-201-24.lab +noall +answer
```

```text
18:22:55
edge.se-201-24.lab.	20	IN	A	10.53.0.81
edge.se-201-24.lab.	20	IN	A	10.53.0.81

```

**Команда (21:22:55.859+03:00):**

```bash
date +%T; rndc stop; date +%T
```

```text
18:22:56
18:22:56

```

**Команда (21:23:26.177+03:00):**

```bash
date +%T; time dig @10.53.0.53 edge.se-201-24.lab +tries=1 +timeout=30; date +%T
```

```text
18:23:26
;; communications error to 10.53.0.53#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 edge.se-201-24.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached
18:23:56

real	0m30.034s
user	0m0.003s
sys	0m0.003s
```

**Команда (21:23:56.502+03:00):**

```bash
date +%T; time dig @10.53.0.53 edge.se-201-24.lab +tries=1 +timeout=30; date +%T
```

```text
18:23:56
;; communications error to 10.53.0.53#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 edge.se-201-24.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached
18:24:26

real	0m30.037s
user	0m0.003s
sys	0m0.003s
```

**Команда (21:24:26.836+03:00):**

```bash
date +%T; time dig @10.53.0.54 edge.se-201-24.lab +tries=1 +timeout=30; date +%T
```

```text
18:24:27

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.54 edge.se-201-24.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 20498
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;edge.se-201-24.lab.		IN	A

;; ANSWER SECTION:
edge.se-201-24.lab.	30	IN	A	10.53.0.81

;; Query time: 1803 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
;; WHEN: Sun Dec 13 18:24:28 UTC 2026
;; MSG SIZE  rcvd: 63

18:24:28

real	0m1.810s
user	0m0.004s
sys	0m0.002s
```

**Команда (21:24:28.946+03:00):**

```bash
date +%T; named -u bind -c /lab/named.conf; date +%T
```

```text
18:24:29
18:24:29

```

**Команда (21:24:29.337+03:00):**

```bash
for i in $(seq 1 45); do a=$(dig @10.53.0.53 edge.se-201-24.lab +short +tries=1 +timeout=3); echo "$(date +%T) $a"; [ "$a" = 10.53.0.81 ] && break; sleep 2; done
```

```text
18:24:29 
18:24:31 
18:24:33 
18:24:35 
18:24:37 
18:24:39 
18:24:41 
18:24:43 
18:24:45 
18:24:47 
18:24:49 
18:24:51 
18:24:53 
18:24:55 
18:24:57 
18:24:59 10.53.0.81

```

**Команда (21:24:59.786+03:00):**

```bash
dig @10.53.1.1 se-201-24.lab SOA +norec +short; named-checkzone se-201-24.lab /lab/zone/se-201-24.lab.zone
```

```text
ns.se-201-24.lab. admin.se-201-24.lab. 2026121304 3600 600 86400 60
zone se-201-24.lab/IN: loaded serial 2026121304
OK

```

### Результати після очікування TTL + 10 = 30 с

| Запит | status / timeout | ANSWER | real |
|---|---|---|---|
| resolver-a, перший | тайм-аут | немає A | 0m30.034s |
| resolver-a, другий | тайм-аут | немає A | 0m30.037s |
| resolver-b | NOERROR | A 10.53.0.81; TTL 30 | 0m1.810s |

### Постмортем

1. **Причина:** авторитативний сервер зупинено через `rndc stop`. За 30 с TTL запису `edge` (20 с) завершився.
2. **Наслідки:** resolver-a двічі не відповів за відведений час, а resolver-b повернув стару адресу `10.53.0.81` завдяки serve-stale.
3. **Хронологія (UTC):** зупинка — 18:22:55.859, запуск — 18:24:28.946, перша успішна відповідь у циклі — 18:24:59.
4. **Роль кешу:** serve-stale дозволяє використовувати записи навіть після завершення TTL, якщо авторитативний сервер недоступний. Проте це не заміна резервному DNS-серверу.
5. **Запобігання:** варто мати другий авторитативний NS на незалежному сервері, налаштувати моніторинг і використовувати serve-stale для тимчасових збоїв.

### Відповіді на питання

1. TTL простроченої відповіді становив 30 с, хоча початковий TTL `edge` — 20 с. Значення 30 с визначає `serve-expired-reply-ttl`, а `serve-expired-ttl: 3600` визначає, наскільки старий запис ще дозволено використовувати.
2. Обидва запити до resolver-a тривали близько 30 с (30.034 і 30.037 с). Отже, припущення про швидшу повторну відповідь не підтвердилося. Клієнт дочекався timeout, але це не означає, що резолвер встиг повернути SERVFAIL.
3. Після запуску named відповіді відновилися не одразу. Можливі причини — кешування помилки або збережена інформація про недоступність сервера. Точна причина в цьому досліді не встановлена.
4. Serve-stale може заважати під час перенесення сервісу на іншу IP-адресу. Наприклад, після зміни `www` з `10.53.0.80` на `10.53.0.81` клієнт міг би довше отримувати стару адресу, яка вже не працює.

## Фінальний файл зони

Підсумкова зона містить усі записи завдання 3, оновлену адресу `www` (`10.53.0.81`) і новий запис `new-fyoxr` (`10.53.0.80`). Сервер запущено, перевірка синтаксису пройшла успішно. Файл: [se-201-24.lab.zone](se-201-24.lab.zone).

```dns
; Zone se-201-24.lab — starting version.
; After every change: increase the serial, then run  zone-reload
$TTL 90
@     45 IN SOA ns.se-201-24.lab. admin.se-201-24.lab. (
            2026121304 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            60         ; minimum
        )
@     IN NS ns.se-201-24.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----

www IN A 10.53.0.81
docs IN CNAME www
mail IN A 10.53.0.80
@ IN MX 30 mail
@ IN TXT "lab-token=5b301a5b"
edge 20 IN A 10.53.0.81

new-fyoxr IN A 10.53.0.80
```

**Команда (21:25:00.111+03:00):**

```bash
dig @10.53.1.1 www.se-201-24.lab +norec +short; dig @10.53.1.1 new-fyoxr.se-201-24.lab +norec +short
```

```text
10.53.0.81
10.53.0.80

```

## Висновки

У ході роботи перевірено ієрархію DNS від root до власної зони, налаштовано записи A, CNAME, MX і TXT. Результати показали, що після оновлення зони авторитативний сервер одразу повертає нові дані, а резолвер продовжує використовувати кеш. У цьому варіанті позитивний TTL становив 90 с, а негативний — 45 с. Під час зупинки авторитативного сервера resolver-b залишався здатним повернути адресу завдяки serve-stale.

**Цікаві спостереження:** навіть із `--path-as-is` nginx повернув нормалізований path `/search`, хоча request URI залишився `/orders/../search`. Також TTL запису NS на TLD-сервері становив 3600 с, а у власній зоні — 90 с. Це показує, що TTL делегування і запису дочірньої зони можуть відрізнятися.

**Що потребує додаткової перевірки:** чому resolver-a після запуску named ще близько 30 с не повертав адресу? У конфігурації є `infra-host-ttl: 60` та `infra-cache-max-rtt: 3000`, але за отриманими результатами не можна точно відокремити вплив infra-cache від кешування помилок. Для цього потрібне детальніше журналювання Unbound або `unbound-control dump_infra`.

## Використання ШІ

Під час виконання лабораторної роботи використовувався llama з Qwen 4 35B-A3B

| Зміст запиту | Призначення |
|---|---|
| Я приложил тебе историю чата телеграмм группы. я 24 номер, объясни что мне нужно делать, при учёте отсутствия любых работ до сего момента. | Отриманя road-map виконнання |
| Исходя из той инфы что я тебе приложил, собери .md по шаблону | Підготовка звіту |

## Джерела

- Стенд і бланк: https://github.com/sergeyscherba/opism-lab-DNS
- Методичка `DNS_методичка_UK.pdf`, отримана з теми «Матеріали» навчальної групи.
- URI: https://www.rfc-editor.org/rfc/rfc3986
- Негативне кешування: https://www.rfc-editor.org/rfc/rfc2308
- Serve-stale: https://www.rfc-editor.org/rfc/rfc8767
- Прогнози з часовими мітками: [predictions.md](predictions.md).


