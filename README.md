# Ajnaht — Services Marketplace and Hotel Reservations

A Laravel platform for a services marketplace with hotel reservations on the side: vendors with products and services, categories, projects, documents, a blog, and a management dashboard, plus a REST API for the mobile app. Laravel 11 with Sanctum and JWT.

## What it does

- Public website: services and service sections, hotels and hotel details, reservations (new reservation, search old reservations), project status, blog posts.
- Vendors: each vendor belongs to a subcategory and has products (including discounted and new product listings).
- Dashboard for the site administrator (`role:مسؤول`) covering categories, subcategories, vendors, products, services, projects, reservations, documents and site data.
- API for the app: register / login / profile / logout, OTP generation and OTP login, password change by OTP, and the category → subcategory → vendor → products browsing tree.

## Tech stack

- PHP 8.2+, Laravel 11
- MySQL (see `.env.example`)
- Laravel Sanctum + `tymon/jwt-auth` for the API
- Blade views with Vite

## Main models

`Category`, `SubCategory`, `Vendor`, `Product`, `Service`, `ServiceSection`, `Project`, `Reservation`, `ReserDetail`, `Hotel`, `Price`, `Period`, `Document`, `DocsType`, `DocsFile`, `Plog`, `SiteData`, `Provider`, `User`, `UserOtp`

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
# set the DB_* values in .env
php artisan migrate
npm install
npm run build
php artisan serve
```

## Main API routes

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | Account and token |
| POST | `/api/auth/otp/generate`, `/api/auth/otp/login` | OTP login |
| GET | `/api/auth/profile` | Current user |
| GET | `/api/category` | Categories |
| GET | `/api/category/subCategory/{cat}` | Subcategories of a category |
| GET | `/api/category/subCategory/vendors/{sub}` | Vendors of a subcategory |
| GET | `/api/category/subCategory/vendors/products/{vendor}` | Products of a vendor |
