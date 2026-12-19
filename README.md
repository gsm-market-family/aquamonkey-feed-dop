# Фид товаров aquamonkey.pl с характеристиками

Обновляется автоматически каждый день (~5:00 по Варшаве). Вручную не править.

| Файл | Что |
|---|---|
| [`products.jsonl`](https://raw.githubusercontent.com/gsm-market-family/aquamonkey-feed-dop/main/products.jsonl) | все товары aquamonkey.pl: одна строка = один товар (JSON) |
| [`products.jsonl.gz`](https://raw.githubusercontent.com/gsm-market-family/aquamonkey-feed-dop/main/products.jsonl.gz) | то же, сжатое gzip |
| [`meta.json`](https://raw.githubusercontent.com/gsm-market-family/aquamonkey-feed-dop/main/meta.json) | когда собран, сколько товаров, новые товары за день |

Прямая ссылка для загрузки (без входа в GitHub):
`https://raw.githubusercontent.com/gsm-market-family/aquamonkey-feed-dop/main/products.jsonl`

## Поля строки

- `id` — ID товара в Magento, `sku` — SKU; `name`, `url`, `category`, `brand`
- `price`, `sale_price`, `currency` (PLN), `availability` (`in_stock` / `out_of_stock`)
- `images`, `description`, `extra_info`, `package_contents`, `warranty`, `weight_kg`
- `documents` — инструкции, брошюры, схемы: `[{"name": "...", "url": "..."}]`
- `specs` — характеристики как на сайте (польский), только заполненные: `{"Moc cieplna, kW": 40, "Złącze": "50 mm", ...}`;
  значение — число, строка или список; единицы — в названии характеристики
- `specs_source` (`api` / `page`), `specs_date` — откуда и когда взяты характеристики

Пустые поля в строку не пишутся.
