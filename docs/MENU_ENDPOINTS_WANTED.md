# Магазины, которым нужен адрес меню

Работающих магазинов в реестре: **348**. Обход заходит в **262**, полку отдают **240**.

Этот файл собирается скриптом `scripts/menu-endpoints-wanted.py` по последнему прогону — правит его не рука, а следующий запуск.

## Что с этим делать

Открыть сайт магазина, найти страницу, где реально видны товары с весами, и дописать строку в `data/menu-endpoints.json`:

```json
{
  "licenseNumber": "OCM-CAURD-24-000051",
  "menuUrl": "https://thespotdispensary.com/menu/?category=flowers",
  "platform": "BLAZE",
  "robotsAllows": true,
  "flowerVisibleWithoutLogin": true,
  "ageGate": "none",
  "checkedAt": "2026-09-18",
  "notes": "Прямая ссылка на категорию Flower."
}
```

- `menuUrl` — адрес, на котором видно **цветок**, а не главная магазина. Категория лучше общего меню: на общем меню коллектор читает вейпы и съедобное вместе с банками.
- `platform` — `DUTCHIE`, `BLAZE`, `TREEZ`, `IHEARTJANE`, `MEADOW`, `PROPRIETARY` или `OTHER`. Не знаете — `OTHER`.
- `flowerVisibleWithoutLogin` — видно ли товары **без входа в аккаунт**. Если меню требует логин, ставьте `false` и `menuUrl: null`: за логин мы не ходим.
- `ageGate` — `none`, `simple-button`, `terms-checkboxes` (галочки «мне 21» и «согласен с условиями», разрешены владельцем 07.10.2026), `date-of-birth-form` или `login`.
- Пустое поле лучше правдоподобной догадки. Не уверены — `null` и напишите почему в `notes`.

Проверить перед коммитом: `python scripts/validate-menu-endpoints.py`.

## Пусто — 22

| Магазин | Город | Сайт | Почему пусто |
|---|---|---|---|
| Proud New York Cannabis LLC | ASTORIA | https://proudnewyork.com | страница вернула ноль товаров |
| HIGH CITY CANNABIS LLC | Astoria | https://www.highcityny.com | страница вернула ноль товаров |
| Just a Little Higher Briarwood ✳️ | Briarwood | https://justalittlehigher.com/ | прочитано 112 товаров, ни один не цветок |
| BK Exotic | Brooklyn | http://www.brooklynexotic.com | страница вернула ноль товаров |
| Caffiend LLC ✳️ | Brooklyn | https://thebushwicknyc.com | стена на странице меню (cloudflare-challenge) — **не трогать** |
| Cannabis Kingdom Inc. | Brooklyn | https://www.bkgrass.com | страница вернула ноль товаров |
| DISPO/BK LLC ✳️ | Brooklyn | https://dispostore.com | товары есть (104), цветка нет |
| Green Room Dispensary LLC | Brooklyn | https://greenroomny.com | страница вернула ноль товаров |
| HAPPY BUDS BROOKLYN | Brooklyn | https://www.happybudsbk.com | страница вернула ноль товаров |
| Lease From Me | Brooklyn | https://easytimesny.com | ссылку на меню не нашли |
| Weedly NYC | Brooklyn | https://weedlynyc.com | страница вернула ноль товаров |
| Empire Plant Services Holdings LLC | Farmingdale | https://www.theartisttree.com/farmingdale-dispensary/ | страница вернула ноль товаров |
| FLUSHING CANNABIS CO | Flushing | https://flushingcannabis.com | ссылку на меню не нашли |
| Mirae Corp | Flushing | https://pureleafflower.nyc | страница вернула ноль товаров |
| LYFE | Long Island City | https://lyfeastoria.com/ | страница вернула ноль товаров |
| Ava Flower Co | New York | https://www.avaflowerco.com | страница вернула ноль товаров |
| Up the River Cannabis Dispensary | Ossining | https://www.uptheriver914.com | robots.txt запрещает — **не трогать** |
| 581 Realty CRD LLC | Springfield Gardens | https://cannabisonconduit.com | ссылку на меню не нашли |
| Gaslight Dispensary | Staten Island | https://gaslightdispensary.com | страница вернула ноль товаров |
| Gaz Station | Staten Island | https://www.gazstationny.com | страница вернула ноль товаров |
| Mindset Cannabis Shop | Tarrytown | https://mindsettarrytown.com | ссылку на меню не нашли |
| MECCA CANNABIS | Woodhaven | https://meccany.com | стена на странице меню (cloudflare-challenge) — **не трогать** |

✳️ — адрес в `menu-endpoints.json` уже есть, и всё равно пусто: значит записанный адрес больше не тот.

## Полка читается не до конца — 2

Здесь адрес есть и меню отвечает, но отдаёт меньше, чем само объявляет. Листание таким не помогло — им нужен прямой адрес категории.

| Магазин | Держим | Меню объявляет | Сайт |
|---|---:|---:|---|
| Leafy NYC II LLC | 18 | 239 | https://www.newamsterdam.nyc |
| OZ Dispensary | 86 | 139 | https://ozdispensary.com/ |

## Сюда не ходим

- **70** магазинов на паузе (`data/menu-paused.json`): их меню Dutchie открывается в окне dutchie.com, которое с 24.09 отвечает автоматическим браузерам только проверкой «вы не бот?». Плановый прогон к ним не ходит, на сайте остаётся их последняя прочитанная полка. Проверить, не открылся ли Dutchie, можно ручным прогоном «Dutchie menus, slowly».
- **0** магазинов держат меню на Leafly или Weedmaps. Это чужая витрина, а не витрина магазина, и читать её мы не будем — адрес такого меню в файл добавлять не нужно.
- **9** магазинов не имеют сайта в реестре; см. `docs/MISSING_WEBSITES.md`. Найдётся сайт — магазин сам попадёт в обход.
- **7** магазинов запретили обход в своём `robots.txt`. Мы спросили и получили отказ — это ответ, а не пробел, и искать им адрес меню не нужно. Отказ обычно приходит не от магазина, а от платформы, на которой стоит его витрина, и тогда уходит не один магазин, а все её. Список только растёт: сайт, который не отдал `robots.txt`, считается разрешившим, так что попасть сюда можно лишь по ясно объявленному запрету.
  - MZDZ Corp — Brooklyn, http://www.coneyislandcannabisny.com
  - The GARDEN CLUB — Brooklyn, https://thegardenclubbk.com/
  - Tiki Leaves LLC — Brooklyn, http://www.tikileaves.com
  - Kushie — Forest Hills, https://kushieny.com
  - CannaBees — Maspeth, https://cannabeesdispensary.com
  - Good Company — New York, https://goodcompanyshop.com
  - Green Land Retail LLC — Staten Island, https://greenlandny.com

