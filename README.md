# kanyaka_goldrate

`kanyaka_goldrate` is a lightweight companion Django service to the main [Kanyaka](https://github.com/DhanyaHegdek/Kanyaka) app. It has two jobs: mirror Shopify's product catalog into a local database via webhooks, and automatically recalculate and push jewelry prices back to Shopify based on a live gold rate + pricing config.

## What it does

### Products (`products` app)
- **`POST /webhook/product/CreateUpdate/`** — Shopify product create/update webhook (HMAC-verified). Stores/updates the full product record locally, including variants, options, and images, in a relational schema (`Product`, `Variant`, `Option`, `ProductImage`).
- **`POST /webhook/product/delete/`** — Shopify product delete webhook (HMAC-verified). Removes the matching local product.
- All webhook payloads are logged via a `WebhookLog` model and Python's `logging` module.
- Registered in Django admin with inline editing for variants, options, and images.

### Gold Rate / Pricing (`gold_rate` app)
- **`PricingConfig` model** — stores the current 22K/24K gold rate, GST percentage, and making charge. Only one row is allowed (admin enforces this via `has_add_permission`).
- **`GET /gold-rate/`** — returns the current pricing config as JSON.
- **`POST /update-gold-rate/`** — updates the gold rate / GST / making charge, then triggers a full repricing (`update_all_prices()`), which also fires automatically whenever `PricingConfig` is saved via `.save()` (see `models.py`).
- **`update_all_prices()`** (`gold_rate/services/engine.py`) — fetches all products from Shopify, calculates a new price per variant from weight × gold rate + making charge (+ GST), and pushes the updated price back to each Shopify variant via the REST Admin API.

## Tech Stack

- **Framework:** Django 6.0
- **API:** Django REST Framework
- **Database:** PostgreSQL
- **External integration:** Shopify Admin REST API
- **Static files:** WhiteNoise
- **Server:** Gunicorn
- **Config:** python-dotenv

## Project Structure

```
kanyaka_goldrate/
├── newone/             # Django project root (settings, urls, config, wsgi/asgi)
├── products/           # Shopify product webhook receiver + local catalog mirror
├── gold_rate/          # Pricing config + repricing engine
│   └── services/       # pricing.py, engine.py, shopify.py
├── manage.py
├── requirements.txt
└── Procfile
```

## Routes

| Path                                  | Method | Purpose                                             |
|-----------------------------------------|--------|------------------------------------------------------|
| `/admin/`                                | GET    | Django admin                                          |
| `/webhook/product/CreateUpdate/`         | POST   | Shopify product create/update webhook (HMAC-verified) |
| `/webhook/product/delete/`               | POST   | Shopify product delete webhook (HMAC-verified)         |
| `/gold-rate/`                            | GET    | Current gold rate / GST / making charge as JSON        |
| `/update-gold-rate/`                     | POST   | Update pricing config and trigger repricing            |

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/DhanyaHegdek/kanyaka_goldrate.git
cd kanyaka_goldrate
```

### 2. Create a virtual environment and install dependencies

```bash
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

> Note: `requirements.txt` in this repo is UTF-16 encoded. Most tools (including `pip`) handle this fine, but if you hit an encoding error, re-save the file as UTF-8 first.

### 3. Configure environment variables

Create a `.env` file in the project root:

```
SHOPIFY_ACCESS_TOKEN=your_shopify_admin_api_token
SHOP_URL=https://your-store.myshopify.com
SHOPIFY_WEBHOOK_SECRET=your_webhook_secret
```

### 4. Database

`DATABASES` in `newone/settings.py` currently points at a specific hardcoded PostgreSQL instance (including a plaintext password). Point it at your own Postgres database, then run:

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 5. Run the server

```bash
python manage.py runserver
```

`/admin/` gives you the Django admin to inspect synced products and edit the pricing config directly (which will also trigger a live repricing against Shopify).

## Deployment

```
gunicorn newone.wsgi --bind 0.0.0.0:$PORT
```

Shopify's product create/update/delete webhooks need to be registered against your deployed domain for this service to receive events.

## Known Issues

A few things worth fixing before relying on this in production:

- **`create_or_update_product` return mismatch:** `products/services.py` returns a single `Product` object, but `products/views.py` unpacks it as `product, error = create_or_update_product(data)` — this will raise a `TypeError` on every webhook call. Either make the service return a `(product, error)` tuple, or fix the unpacking in the view.
- **Broken `get_metafields`:** `gold_rate/services/shopify.py`'s `get_metafields()` calls itself recursively with an undefined `product` variable, which will raise a `NameError`/infinite recursion if ever called. It also isn't currently used by `update_all_prices()`, so it's dead code for now — but should be fixed or removed.
- **Duplicate/dead view functions:** `gold_rate/views.py` defines `shopify_product_update` and `shopify_product_webhook` twice, with the second definitions overriding the first. Also, `PricingConfig.objects.update_or_create(purity="22K", ...)` in the second `shopify_product_update` references fields (`purity`, `rate`) that don't exist on the `PricingConfig` model — this function would fail if it were ever wired into `urls.py` (it currently isn't).
- **CSRF middleware is disabled** (`'django.middleware.csrf.CsrfViewMiddleware'` is commented out in `MIDDLEWARE`), and most views use `@csrf_exempt` anyway. Fine for webhook endpoints that verify HMAC, but be careful if you add any browser-facing forms.

## Security Notes

- `SECRET_KEY` and the database password are hardcoded in `newone/settings.py`. Move these into environment variables and rotate the database password, since it's currently exposed in the repo.
- `DEBUG = False` is already set, which is good for production, but double-check `ALLOWED_HOSTS` matches your actual deployment domain.
