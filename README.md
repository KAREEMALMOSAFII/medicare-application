# Medicare

[![CI](https://github.com/KAREEMALMOSAFII/medicare-application/actions/workflows/ci.yml/badge.svg)](https://github.com/KAREEMALMOSAFII/medicare-application/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A REST API that connects **pharmacies** with **medicine warehouses**. Warehouses publish their stock, pharmacies browse and search it, place orders and follow them through to payment, and both sides get monthly reports. Built with Laravel 10, MySQL and Passport token authentication.

It was a team university project; this repository is the backend.

## Features

- **Two account types** with separate registration and login: `warehouse` and `pharmacy`. Password reset and profile editing are included.
- **Token auth** with Laravel Passport on every protected route.
- **Product catalogue.** Warehouses create, edit and delete products (scientific name, trade name, type, company, quantity, price, expiry date). Pharmacies browse all products, search by name, filter by type and list the products of one warehouse.
- **Favorites.** A pharmacy can save products and warehouses.
- **Orders.** A pharmacy places an order with its content as JSON. Warehouse and pharmacy each have their own list, detail, edit and delete endpoints, with `status` and `pay_status` fields.
- **Monthly reports** of orders for each warehouse and pharmacy.
- **Expiry cleanup.** The `ex_date` Artisan command deletes products past their expiry date, and the scheduler runs it every minute.
- **Notifications** when an order is created.

## Endpoints

Everything is under `/api`. Routes marked **auth** need `Authorization: Bearer <token>`.

| Area | Routes |
| --- | --- |
| Accounts | `POST /warehouse/register`, `/warehouse/login`, `/warehouse/forget`, `/pharmacy/register`, `/pharmacy/login`, `/pharmacy/forget`; **auth:** `GET /logout`, `POST /reset_password`, `/edit_information`, `DELETE /delete_user` |
| Products | `GET /all_products`, `/one_product/{id}`, `/pharmacy/searching/{name}`, `/show_all_warehouses`, `/show_products_in_warehouse/{id}`, `/show_types`; `POST /show_all_products_in_one_type`; **auth:** `GET /warehouse/all_products`, `/warehouse/one_product/{name}`, `/show_my_favorites`; `POST /create_product`, `/add_or_delete_from_favorites`; `PUT /edit_product/{id}`; `DELETE /delete_product/{id}` |
| Orders (**auth**) | `GET /all_orders_warehouse`, `/all_orders_pharmacy`, `/show_one_order_to_warehouse/{id}`, `/show_one_order_to_pharmacy/{id}`; `POST /create_order`, `/edit_orders_warehouse/{id}`, `/edit_orders_pharmacy/{id}`; `DELETE /delete_orders_warehouse/{id}`, `/delete_orders_pharmacy` |
| Reports (**auth**) | `POST /show_all_reports_warehouse`, `/show_all_reports_pharmacy` |

## Data model

`users` (warehouses and pharmacies) · `products` (belong to a warehouse) · `orders` (a pharmacy and a warehouse, JSON content, status and payment status) · `favorites` · `reports` · `notifications`. See `database/migrations`.

## Run it

You need PHP 8.1+, Composer and MySQL.

```bash
composer install
cp .env.example .env            # set DB_DATABASE, DB_USERNAME, DB_PASSWORD
php artisan key:generate
php artisan migrate
php artisan passport:install    # creates the Passport keys and clients
php artisan serve               # http://localhost:8000/api
php artisan schedule:work       # in a second terminal: runs the expiry cleanup
```

## Notes

- The routes use mixed naming styles (`snake_case` paths, `camelCase` and lowercase controller names) because they grew organically. Renaming them would break existing API clients, so they were left as they are.
- Only the default Laravel example tests exist so far.
