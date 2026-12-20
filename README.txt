ROYAL CLASH — WEB BUILD
1. Для локального теста откройте index.html в современном браузере.
2. Для публикации загрузите содержимое папки на статический хостинг (например, GitHub Pages или itch.io).
3. PWA: для установки как веб-приложения добавьте регистрацию service worker в index.html перед закрывающимся </body>:
   <script>if('serviceWorker' in navigator) navigator.serviceWorker.register('./sw.js');</script>
4. Для Google Play потребуется отдельная Android-сборка (например, через Trusted Web Activity/Bubblewrap), HTTPS-домен, иконки, тестирование и соответствие правилам Google Play.
Это ранний прототип. Прогресс пока хранится только в памяти текущей вкладки; серверного мультиплеера и сохранения аккаунта нет.
