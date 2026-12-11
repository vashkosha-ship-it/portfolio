# Amainatari — портфолио

Сайт-портфолио UX/UI дизайнера Amainatari: приложения, сайты, брендинг, исследования брендов, презентации, полиграфия, моушн и 3D.

Сайт статический: `index.html` и папка `img/` с обложками, слайдами и видео. Сборка не нужна.

## Как открыть

- Локально: откройте `index.html` в браузере. Видео в части браузеров запускается только с веб-сервера, например `python3 -m http.server`.
- Онлайн: Settings → Pages → Source: «Deploy from a branch», ветка `main`, папка `/ (root)`. Через минуту сайт появится по адресу `https://vashkosha-ship-it.github.io/portfolio/`.

## Как добавить работу

Список проектов лежит в начале блока `<script>` в `index.html`, в массиве `P`. У каждого проекта:

- `img` — имя обложки в `img/` без `.jpg`;
- `t` — название, `kind` — тип, `d` — описание;
- `k` — раздел фильтра: `app`, `web`, `brand`, `deck` или `graphic`;
- `vinyl: 1` — показать обложку как пластинку, которая выезжает из конверта при наведении;
- `g` — список дополнительных слайдов (необязательно);
- `u` — ссылка на кейс на Behance (необязательно);
- `v` — видео вместо картинки (необязательно).

Если у новой картинки пропорции не 781×613, добавьте её в объект `SZ` рядом.

## Прямые ссылки на работы

Каждую работу можно открыть по ссылке с решёткой, например `https://vashkosha-ship-it.github.io/portfolio/#aegis`. Короткие имена: aegis, shest-nedel, poster, semicvetik, unbounded, f7, kladbishche, neverlove, doklad, avtorskie-prava, fastfood, sport, domino, geometry, pechenka, hot-black, kuhni, mayaki, fonar, newyear, yandex, paycent, biolab, house, meditation, flowers.

## Секреты на странице

- На холсте: V — перемещение, P — перо, C — комментарий, S — стикер, / — сообщение в чат курсора.
- Ctrl K — поиск по работам.
- ↑ ↑ ↓ ↓ ← → ← → B A — пасхалка.
