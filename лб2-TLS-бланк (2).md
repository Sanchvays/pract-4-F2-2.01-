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
| Версія OpenSSL |OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)|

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
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 012811
notBefore=Dec 21 08:58:48 2026 GMT
notAfter=Dec 21 08:58:48 2056 GMT
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):

```text
Примітка: першу спробу lego після перезапуску стенда (08:59:25) було відхилено з помилкою
accountDoesNotExist, бо у /lab/work/lego залишився акаунт зі старого Pebble. Каталог видалено
(rm -rf /lab/work/lego), lego виконано двічі (09:00:39 і 09:00:53), використано сертифікат
з другого запуску (09:01:01).

2026/12/21 09:01:01 [INFO] [www.s30.lab, app.s30.lab] acme: Validations succeeded; requesting certificates
2026/12/21 09:01:01 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/21 09:01:01 [INFO] [www.s30.lab] Server responded with a certificate.
10.53.0.10 - - [21/Dec/2026:09:00:39 +0000] "GET /.well-known/acme-challenge/io5_17wbon_OQOd8vW0RbBnClcTI16RqUkDAqUiGHRY HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:39 +0000] "GET /.well-known/acme-challenge/io5_17wbon_OQOd8vW0RbBnClcTI16RqUkDAqUiGHRY HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:39 +0000] "GET /.well-known/acme-challenge/io5_17wbon_OQOd8vW0RbBnClcTI16RqUkDAqUiGHRY HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:43 +0000] "GET /.well-known/acme-challenge/z-QVpSJnWicL18o5O3ZhBOQgiyFrSu8VACYj4rTy-NU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:43 +0000] "GET /.well-known/acme-challenge/z-QVpSJnWicL18o5O3ZhBOQgiyFrSu8VACYj4rTy-NU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:43 +0000] "GET /.well-known/acme-challenge/z-QVpSJnWicL18o5O3ZhBOQgiyFrSu8VACYj4rTy-NU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:53 +0000] "GET /.well-known/acme-challenge/Ne67d1X0SpCfH_SdiqyZS07ta3MiWoPODsHwp_qT9ic HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:53 +0000] "GET /.well-known/acme-challenge/Ne67d1X0SpCfH_SdiqyZS07ta3MiWoPODsHwp_qT9ic HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:53 +0000] "GET /.well-known/acme-challenge/Ne67d1X0SpCfH_SdiqyZS07ta3MiWoPODsHwp_qT9ic HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:58 +0000] "GET /.well-known/acme-challenge/35NP1uNOVauua0gtTI6XxRZ8-YuQ0Y8v0Fsu6AGV6gI HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:58 +0000] "GET /.well-known/acme-challenge/35NP1uNOVauua0gtTI6XxRZ8-YuQ0Y8v0Fsu6AGV6gI HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [21/Dec/2026:09:00:58 +0000] "GET /.well-known/acme-challenge/35NP1uNOVauua0gtTI6XxRZ8-YuQ0Y8v0Fsu6AGV6gI HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

Вивід кроку 3.4:

```text
subject=CN = www.s30.lab
issuer=CN = Pebble Intermediate CA 46ca45
notBefore=Dec 21 09:01:01 2026 GMT
notAfter=Dec 21 09:01:00 2031 GMT
serial=0B730CB920A6DE38
X509v3 Subject Alternative Name: 
    DNS:www.s30.lab, DNS:app.s30.lab
subject=CN = Pebble Intermediate CA 46ca45
issuer=CN = Pebble Root CA 012811
```

Вивід кроку 3.5:

```text
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s30.lab
   i:CN = Pebble Intermediate CA 46ca45
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 21 09:01:01 2026 GMT; NotAfter: Dec 21 09:01:00 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)
```

Вивід кроку 3.6:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/21 09:04:01 [notice] 86#86: signal process started
server: s30 (https)
Host: www.s30.lab
SNI: www.s30.lab
protocol: TLSv1.3
Certificate chain
 0 s:CN = www.s30.lab
   i:CN = Pebble Intermediate CA 46ca45
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 21 09:01:01 2026 GMT; NotAfter: Dec 21 09:01:00 2031 GMT
 1 s:CN = Pebble Intermediate CA 46ca45
   i:CN = Pebble Root CA 012811
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 21 08:58:48 2026 GMT; NotAfter: Dec 21 08:58:48 2056 GMT
---
Verify return code: 0 (ok)
server: s30 (https)
Host: app.s30.lab
SNI: app.s30.lab
protocol: TLSv1.3
```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера |CN = Pebble Intermediate CA 46ca45|
| Видавець сертифіката видавця |CN = Pebble Root CA 012811|
| Імена в SAN |DNS:www.s30.lab, DNS:app.s30.lab|
| Строк дії (від – до) |Dec 21 09:01:01 2026 GMT – Dec 21 09:01:00 2031 GMT|
| Тип ключа сервера і алгоритм підпису |ключ EC (id-ecPublicKey, 256 біт), підпис RSA-SHA256|
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 |1 і 2|

1. Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.

2. Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно? - У кроці 3.5 сервер надсилає лише сертифікат сервера. Його видавець це проміжний центр 46ca45, а в --cacert лежить тільки корінь 012811. Клієнт не має проміжного сертифіката, тому не може побудувати шлях від сертифіката сервера до кореня.

3. У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному? - 
id-ecPublicKey, 256 bit - описує відкритий ключ самого сертифіката сервера
sigalg: RSA-SHA256 - описує, чим сертифікат підписано

4. Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації? - Після перезапуску стенда Pebble створює новий корінь і новий проміжний ключ

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```text
=== f1.s30.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f1.s30.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Jun  4 08:19:47 2026 GMT; NotAfter: Dec  1 08:19:47 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 21 08:19:47 2026 GMT; NotAfter: Dec 20 08:19:47 2031 GMT
---
Verify return code: 10 (certificate has expired)
=== f2.s30.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f2.s30.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 21 08:19:47 2026 GMT; NotAfter: Mar 21 08:19:47 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f3.s30.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f3.s30.lab
   i:CN = f3.s30.lab
   v:NotBefore: Dec 21 08:19:47 2026 GMT; NotAfter: Mar 21 08:19:47 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f4.s30.lab
server: web, f4
Certificate chain
 0 s:CN = f4.s30.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 21 08:19:47 2026 GMT; NotAfter: Mar 21 08:19:47 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 21 08:19:47 2026 GMT; NotAfter: Dec 20 08:19:47 2031 GMT
---
```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 |certificate has expired|10 (certificate has expired)|строк дії сертифіката|NotAfter: Dec  1 08:19:47 2026 GMT|випустити й встановити новий сертифікат|
| f2 |unable to get local issuer certificate|21 (unable to verify the first certificate)|сервер не надсилає проміжний сертифікат|у Certificate chain лише запис 0, запису 1 немає|додати сертифікат OPISM Stand Intermediate CA у файл сертифіката сервера|
| f3 |self-signed certificate|18 (self-signed certificate)|Сертифікат самопідписаний|s:CN = f3.s30.lab і i:CN = f3.s30.lab однакові|отримати сертифікат від довіреного центру сертифікації|
| f4 |немає|0|Все нормально|Verify return code: 0 (ok), у ланцюжку два сертифікати|нічого|
| f5 |no alternative certificate subject name matches target host name 'f5.s30.lab'|0|відповідність імені|s:CN = staging.s30.lab а звертаємося до f5.s30.lab|випустити сертифікат з іменем f5.s30.lab у SAN|

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`? - Це f2: сервер не надсилає проміжний сертифікат

2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку. - Це f5. openssl s_client без -verify_hostname перевіряє лише ланцюжок і строки, а ім'я сервера з сертифікатом не звіряє, тому повертає 0.curl звіряє ім'я з SAN. сертифікат виданий на staging.s30.lab, а звернення до f5.s30.lab.

3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`? - Усі п'ять, бо -k вимикає перевірку сертифіката. Втрачається автентифікація сервера

## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` |1|1|0|
| `time_appconnect` |0|3|0|
| `time_starttransfer` |3|2|1|

Вивід кроків 5.2 і 5.3:

```text
0.050977 0.076171 0.104413 0.129761 0.129810 2 1
0.025440 0.050600 0.079124 0.104431 0.104491 2 1
0.025467 0.050609 0.078953 0.104288 0.104347 2 1
0.025436 0.050566 0.104001 0.129387 0.129457 2 1
0.025435 0.050561 0.103885 0.129290 0.129364 2 1
0.025459 0.050584 0.104063 0.129416 0.129519 2 1
0.025489 0.050647 0.079904 0.105276 0.105335 2 1
0.000016 0.000000 0.000000 0.025217 0.025280 2 0
0.000015 0.000000 0.000000 0.025367 0.025429 2 0
```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове |25.5|50.6|79.1|104.4|104.5|1|
| TLS 1.2, нове |25.4|50.6|104.0|129.4|129.5|1|
| 5.3, перший запит |25.5|50.6|79.9|105.3|105.3|1|
| 5.3, другий запит |0.016|0|0|25.2|25.3|0|
| 5.3, третій запит |0.015|0|0|25.4|25.4|0|

RTT, визначений вимірюванням, і з якого значення його визначено: 25,1 мс. Визначено як time_connect мінус time_namelookup для TLS 1.3

1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється? - Один RTT становить приблизно 25 мс.
time_namelookup дорівнює 1 RTT, time_connect дорівнює 2 RTT. Для TLS 1.3 time_appconnect становить 3 RTT, time_starttransfer становить 4 RTT. Для TLS 1.2 time_appconnect становить 4 RTT, time_starttransfer становить 5 RTT.
Від цілого числа RTT вимірювання відрізняється приблизно на 3–4 мс після початку TLS

2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим? - Резолвер лежить за тією самою штучною затримкою. Навіть якщо ім'я в нього в кеші, запит і відповідь проходять мережею. Томуtime_namelookup = 25. Вдвічі більшим він був би, якби резолверу треба було ще раз піти в мережу

3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання. - Один RTT ≈ 25 мс. Новe з'єднання TLS 1.3 дає 4 RTT на запит, TLS 1.2 дає 5 RTT, а запит на вже відкритому з'єднанні 1 RTT.
TLS 1.3: 200 × 4 × 25 мс = 20 с
TLS 1.2: 200 × 5 × 25 мс = 25 с
Одне з'єднання: (4 + 199) × 25 мс ≈ 5 с
З одним з'єднанням виходить приблизно в 4 рази швидше, ніж із новим TLS 1.3

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно: У першому рядку виводу 5.2 (0.050977 0.076171 0.104413 0.129761) time_namelookup дорівнює 51 мс, а в усіх інших вимірюваннях близько 25 мс.

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося: Чому time_namelookup у першому рядку виводу 5.2 дорівнює 51 мс, а в інших = 25 мс

## Декларація використання ШІ

Використовувалися інструменти ШІ: Так

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 |Claude |Привіт я тобі скину методичку та бланк, допоможеш зробити завдання. Напишеш інструкцію що вводити покроково|Покрокова інструкція виконання завдань|
| 2 |Claude |Я варіант s30|Команди з підставленим ідентифікатором s30|
| 3 |Claude |Допоможи з відповідями на питання у 5-тому завданні|Відповіді на завдання 5|
| 4 |Claude |можеш мені написати сложно шукати (Далі скриншот з терміналу)|Вивод завдань 3.3-3.5|


