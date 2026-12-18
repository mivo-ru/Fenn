# Fen Market

Каталог удалённых из App Store приложений для iPhone.
Сайт статический: `index.html` показывает данные из `apps.json`.

## Как выложить на GitHub Pages
1. Создайте репозиторий на GitHub (например `fen-market`) и загрузите в него `index.html`, `apps.json`, `README.md`.
2. Settings → Pages → Source: *Deploy from a branch* → ветка `main`, папка `/ (root)` → Save.
3. Сайт откроется по адресу `https://ВАШ_ЛОГИН.github.io/fen-market/`.

## Как включить админку
1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate.
2. Repository access: *Only select repositories* → ваш репозиторий. Permissions → **Contents: Read and write**.
3. Откройте сайт → «Админ» → введите код доступа → вставьте токен в блок «Подключение к GitHub» → «Запомнить».
4. Добавляйте приложения. Каждое изменение сохраняется коммитом в `apps.json`, сайт обновляется через 1–2 минуты.

## Про безопасность
Код доступа только закрывает интерфейс админки от случайных людей: он проверяется в браузере, и его можно обойти.
Реально данные защищает токен GitHub: без него никто не сможет изменить `apps.json`. Не публикуйте токен и не вставляйте его на чужих устройствах.
