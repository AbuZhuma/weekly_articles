# Неделя 1. TLS 1.3 под капотом

Протокол, который защищает каждый HTTPS-запрос. Разбираю как устроен handshake и почему он уложился в 1 round-trip, что такое forward secrecy и зачем ephemeral-ключи, как работает 0-RTT и чем опасен replay, а также HSTS, preload и Certificate Transparency вокруг самого протокола.

## Источники

1. The Illustrated TLS 1.3 Connection - разбор реального соединения байт за байтом, от ClientHello до прикладных данных, с пояснением каждого поля и шага вывода ключей
   https://tls.ulfheim.net/

2. tls13.xargs.org - то же побайтно, но с упором на криптографию: видно как из key share через ECDHE и HKDF получаются все секреты и ключи
   https://tls13.xargs.org/

3. Cloudflare - A Detailed Look at RFC 8446 (TLS 1.3) - зачем переделали протокол: 1-RTT, удаление слабых алгоритмов, обязательный forward secrecy, что изменилось против 1.2
   https://blog.cloudflare.com/rfc-8446-aka-tls-1-3/

4. Computerphile - Elliptic Curve Diffie-Hellman (видео) - как два узла получают общий секрет по открытому каналу, основа forward secrecy
   https://www.youtube.com/watch?v=NF1pwjL9-DE

5. Cloudflare - Introducing Zero Round Trip Time Resumption (0-RTT) - PSK и session tickets, отправка данных с первым пакетом и почему 0-RTT уязвим к replay
   https://blog.cloudflare.com/introducing-0-rtt/

6. The Illustrated TLS 1.3 Session Resumption - побайтный разбор возобновления сессии и 0-RTT в продолжение источника 1
   https://tls13.ulfheim.net/

7. RFC 8446 - первоисточник. Разделы 2 (Protocol Overview), 4 (Handshake Protocol), 4.2.11 (Pre-Shared Key) и Appendix E (Security Properties)
   https://datatracker.ietf.org/doc/html/rfc8446

8. How does TLS 1.3 work - key schedule (The Cloudflare / RFC key derivation) - полная схема вывода ключей: Early Secret, Handshake Secret, Master Secret и трафиковые ключи
   https://datatracker.ietf.org/doc/html/rfc8446#section-7.1

9. MDN - HTTP Strict Transport Security (HSTS) - заголовок, max-age, includeSubDomains, preload и уязвимость самого первого запроса
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security

10. How Certificate Transparency works - публичные CT-логи, SCT, как браузер проверяет что сертификат не выпущен втихую, контекст инцидента DigiNotar
    https://certificate.transparency.dev/howctworks/
