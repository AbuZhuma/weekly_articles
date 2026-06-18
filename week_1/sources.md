# Неделя 1. Перед сетью: что браузер делает сразу после Enter

Путь запроса, часть 1. Всё, что происходит в браузере между нажатием Enter и отправкой первого пакета в сеть. Адресная строка решает "поиск или адрес", браузер парсит и нормализует URL, проверяет HSTS и может сам поднять схему до HTTPS, отдаёт навигацию на перехват Service Worker, заглядывает в HTTP-кеш и back/forward cache - и только если ответа нет локально, идёт в сеть. Цель статьи - показать, что ещё до DNS браузер проделывает большую работу.

## Источники

1. Chrome - Inside look at modern web browser, Part 2: What happens in navigation - ядро темы: что делает browser process после Enter, UI thread и network thread, beforeunload, начало навигации
   https://developer.chrome.com/blog/inside-browser-part2/

2. MDN - What is a URL - анатомия URL: схема, хост, порт, путь, query, фрагмент, origin
   https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL

3. WHATWG URL Standard - как браузер на самом деле парсит и нормализует URL: алгоритм парсинга, особые схемы, percent-encoding (первоисточник, для глубины)
   https://url.spec.whatwg.org/

4. MDN - Strict-Transport-Security (HSTS) - почему браузер может переключиться на HTTPS ещё до сети, max-age, includeSubDomains, preload
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security

5. hstspreload.org - встроенный в браузеры preload-список: как домен заставляет использовать HTTPS с самого первого захода, без единого HTTP-запроса
   https://hstspreload.org/

6. MDN - Service Worker API - перехват навигации через событие fetch: запрос может вообще не дойти до сети
   https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API

7. Jake Archibald - The Service Worker Lifecycle - когда воркер контролирует страницу и может ответить из своего кеша вместо сети
   https://web.dev/articles/service-worker-lifecycle

8. MDN - HTTP caching - как браузер проверяет свежесть в кеше до обращения к серверу: fresh vs stale, ревалидация, no-store
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching

9. web.dev - Back/forward cache (bfcache) - мгновенное восстановление страницы из снимка в памяти вообще без сети
   https://web.dev/articles/bfcache

10. Chrome - Inside look at modern web browser, Part 1: Architecture - как устроены процессы и потоки браузера, контекст для всего остального (фон под источник 1)
    https://developer.chrome.com/blog/inside-browser-part1/
