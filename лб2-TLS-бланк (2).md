<!--
Бланк звіту до лабораторної роботи «TLS та сертифікати».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ |Сопран Олександр Олександрович|
| Група |F2|
| Ідентифікатор |s30|
| Дата виконання |21.12.2026|
| Середовище | GitHub Codespaces |
| Версія OpenSSL | |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Віддалений сервер |cdn.s30.lab|
| Імена для сертифіката |www.s30.lab, app.s30.lab|
| Ваш сервер (IP) |10.53.1.1|

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```text
08:21:27.089604 IP 10.53.1.1.45526 > 10.53.0.80.80: Flags [P.], seq 1:75, ack 1, win 502, options [nop,nop,TS val 2403604259 ecr 144030741], length 74: HTTP: GET / HTTP/1.1
.D.#....GET / HTTP/1.1
Host: cdn.s30.lab
server: web
Host: cdn.s30.lab
```

Вивід кроку 1.2:

```text
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| рядок запиту `GET /` |є GET / HTTP/1.1|немає|
| заголовок `Host` |є Host: cdn.s30.lab|0|
| тіло відповіді (`server: web`) |є|немає|
| ім'я віддаленого сервера (кількість входжень) |2|1|

1. У якому повідомленні і в якому полі передається ім'я сервера, яке видно в дампі HTTPS? - в HTTPS-дампі знаходиться в ClientHello, в розширенні server_name. Воно передається у відкритому вигляді, бо шифрування ще не почалося.

2. Чому рядок `SNI:` у відповіді сервера порожній для HTTP і заповнений для HTTPS? - Сервер заповнює тим, що отримав у TLS-рукостисканні. У HTTP немає TLS, тому поле порожнє. У HTTPS - cdn.s30.lab

3. Рядок `protocol:` показує HTTP/1.1 для запиту по HTTP і HTTP/2.0 для запиту по HTTPS, хоча обидва запити виконано однією командою `curl` без додаткових ключів. Що визначило версію HTTP у другому випадку? - Версію HTTP визначило узгодження ALPN curl запропонував h2 та http/1.1, а сервер вибрав h2

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=322
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=971
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=75
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

Вивід кроку 2.2 (TLS 1.2):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=217
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=966
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=110
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
    Verify return code: 0 (ok)
```

<!-- Один рядок на кожен запис з виводу 2.1, у тому самому порядку. Напрям: К→С або С→К. -->

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
|---|---|---|---|---|---|
| 1 |К→С|Handshake (22)|-|ClientHello|322|
| 2 |С→К|Handshake (22)|-|ServerHello|118|
| 3 |С→К|ChangeCipherSpec (20)|-|ChangeCipherSpec|-|
| 4 |С→К|ApplicationData (23)|Handshake (22)|EncryptedExtensions|15|
| 5 |С→К|ApplicationData (23)|Handshake (22)|Certificate|971|
| 6 |С→К|ApplicationData (23)|Handshake (22)|CertificateVerify|75|
| 7 |С→К|ApplicationData (23)|Handshake (22)|Finished|48|
| 8 |К→С|ChangeCipherSpec (20)|-|ChangeCipherSpec|-|
| 9 |К→С|ApplicationData (23)|Handshake (22)|Finished|48|
| 10 |К→С|ApplicationData (23)|Alert (21)|Alert|-|


Вивід кроків 2.3 і 2.4:

```text
2.3:
 extension_type=server_name(0), length=16
          0000 - 00 0e 00 00 0b 63 64 6e-2e 73 33 30 2e 6c 61   .....cdn.s30.la
          000f - 62                                             b
        extension_type=ec_point_formats(11), length=4

2.4:
[1] 61
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 67
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт |322|217|
| Номер першого запису, тип якого спостерігач не бачить |4 EncryptedExtensions|немає|
| Кількість RTT від ClientHello до першого HTTP-запиту |1|2|
| Чи видно сертифікат у дампі (результат 2.4) |ні - 0|так - 2|
| Обраний протокол ALPN |h2|h2|

1. За якими рядками виводу 2.1 визначено, з якого запису починається шифрування? Що бачить спостерігач замість типу кожного наступного запису? - Шифрування починається з запису 4. Спостерігач бачить лише тип 23 та довжину

2. Чому ClientHello у TLS 1.3 довший, ніж у TLS 1.2? Назвіть розширення, яке за рахунок цього скорочує рукостискання на один RTT. - У TLS 1.3 -  322 | TLS 1.2 - 217. Різницю дають розширення, що додаються в TLS 1.3. Головне з них key_shareза допомогою нього клієнт відразу надсилає свою частку ключа

3. Довжина розширення `server_name` у виводі 2.3 становить 17 байт для імені з 12 символів. З яких частин складається це значення і яким воно буде для вашого імені? - -

4. Навіщо в TLS 1.3 передається запис ChangeCipherSpec, якщо в рукостисканні він нічого не змінює? - ChangeCipherSpec у TLS 1.3 нічого не змінює і потрібен лише для сумісності з мережевими пристроями

## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```text
curl -sS --cacert /lab/tls/acme-root.crt https://www.s30.lab/
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 323d9a
notBefore=Dec 21 08:19:49 2026 GMT
notAfter=Dec 21 08:19:49 2056 GMT
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):

```text
2026/12/21 08:47:01 No key found for account admin@s30.lab. Generating a P256 key.
2026/12/21 08:47:01 Saved key to /lab/work/lego/accounts/ca.lab_14000/admin@s30.lab/keys/admin@s30.lab.key
2026/12/21 08:47:01 [INFO] acme: Registering account for admin@s30.lab
!!!! HEADS UP !!!!

Your account credentials have been saved in your Let's Encrypt
configuration directory at "/lab/work/lego/accounts".

You should make a secure backup of this folder now. This
configuration directory will also contain certificates and
private keys obtained from Let's Encrypt so making regular
backups of this folder is ideal.
2026/12/21 08:47:01 [INFO] [www.s30.lab, app.s30.lab] acme: Obtaining SAN certificate
2026/12/21 08:47:02 [INFO] [app.s30.lab] AuthURL: https://ca.lab:14000/authZ/foA14QJzOsW_eMZ9qEIlgmzEMMPLR1_bxT-ze_1Ix8E
2026/12/21 08:47:02 [INFO] [www.s30.lab] AuthURL: https://ca.lab:14000/authZ/9WXDV5oUQjtLU8kgprZw2XzL12rXvYw49PEwTe5qiD8
2026/12/21 08:47:02 [INFO] [www.s30.lab] acme: Could not find solver for: tls-alpn-01
2026/12/21 08:47:02 [INFO] [www.s30.lab] acme: use http-01 solver
2026/12/21 08:47:02 [INFO] [app.s30.lab] acme: Could not find solver for: tls-alpn-01
2026/12/21 08:47:02 [INFO] [app.s30.lab] acme: use http-01 solver
2026/12/21 08:47:02 [INFO] [www.s30.lab] acme: Trying to solve HTTP-01
2026/12/21 08:47:09 [INFO] [www.s30.lab] The server validated our request
2026/12/21 08:47:09 [INFO] [app.s30.lab] acme: Trying to solve HTTP-01
2026/12/21 08:47:14 [INFO] [app.s30.lab] The server validated our request
2026/12/21 08:47:14 [INFO] [www.s30.lab, app.s30.lab] acme: Validations succeeded; requesting certificates
2026/12/21 08:47:14 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/21 08:47:14 [INFO] [www.s30.lab] Server responded with a certificate.
10.53.0.10 - - [21/Dec/2026:08:47:02 +0000] "GET /.well-known/acme-challenge/K_9sHOmJycJboPW27_i2wA69k3-sVd82jJls3KO1Xn0 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:08:47:02 +0000] "GET /.well-known/acme-challenge/K_9sHOmJycJboPW27_i2wA69k3-sVd82jJls3KO1Xn0 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:08:47:02 +0000] "GET /.well-known/acme-challenge/K_9sHOmJycJboPW27_i2wA69k3-sVd82jJls3KO1Xn0 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:08:47:09 +0000] "GET /.well-known/acme-challenge/9bkkv-8lwP8f-xiE0oIGxEYP4WH324N46yaUZ25w0AA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:08:47:09 +0000] "GET /.well-known/acme-challenge/9bkkv-8lwP8f-xiE0oIGxEYP4WH324N46yaUZ25w0AA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:08:47:09 +0000] "GET /.well-known/acme-challenge/9bkkv-8lwP8f-xiE0oIGxEYP4WH324N46yaUZ25w0AA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

Вивід кроку 3.4:

```text
subject=CN = www.s30.lab
issuer=CN = Pebble Intermediate CA 5a96ec
notBefore=Dec 21 08:47:14 2026 GMT
notAfter=Dec 21 08:47:13 2031 GMT
serial=16973AD835682445
X509v3 Subject Alternative Name: 
    DNS:www.s30.lab, DNS:app.s30.lab
subject=CN = Pebble Intermediate CA 5a96ec
issuer=CN = Pebble Root CA 323d9a
```

Вивід кроку 3.5:

```text

```

Вивід кроку 3.6:

```text

```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | |
| Видавець сертифіката видавця | |
| Імена в SAN | |
| Строк дії (від – до) | |
| Тип ключа сервера і алгоритм підпису | |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | |

1. Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.

2. Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно?

3. У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному?

4. Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації?

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```text

```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | | | | | |
| f2 | | | | | |
| f3 | | | | | |
| f4 | | | | | |
| f5 | | | | | |

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?

2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.

3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?

## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | | | |
| `time_appconnect` | | | |
| `time_starttransfer` | | | |

Вивід кроків 5.2 і 5.3:

```text

```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове | | | | | | |
| TLS 1.2, нове | | | | | | |
| 5.3, перший запит | | | | | | |
| 5.3, другий запит | | | | | | |
| 5.3, третій запит | | | | | | |

RTT, визначений вимірюванням, і з якого значення його визначено:

1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?

2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?

3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <!-- так / ні -->

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | | | |
