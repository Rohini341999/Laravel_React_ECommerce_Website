# Laravel + React E-Commerce Starter

![React](https://img.shields.io/badge/React-17-61DAFB)
![Laravel](https://img.shields.io/badge/Laravel-8-FF2D20)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1)

A full-stack e-commerce learning project split across two branches: a **React**
storefront/admin shell on `main` and a **Laravel 8** REST API on `laravel8-backend`.
The React app is wired to `http://localhost:8000` and includes public auth pages plus an
admin layout.

> **Status:** starter/scaffold. Routing, layout, and API wiring are in place; the product,
> cart, and order features are the next step.

---

## Branch layout

| Branch | Contents |
|--------|----------|
| `main` | React 17 app (CRA, React Router 5, Bootstrap 5, Axios) |
| `laravel8-backend` | Laravel 8 API (Sanctum, MySQL, Laravel UI) |
| `part2/auth_login_register` | Auth work-in-progress branch |
| `bug/react_router_switch_issue` | Router debugging branch |

Because the two halves live on separate branches, check out each one into its own
folder:

```bash
git clone -b main https://github.com/Rohini341999/Laravel_React_ECommerce_Website.git frontend
git clone -b laravel8-backend https://github.com/Rohini341999/Laravel_React_ECommerce_Website.git backend
```

## Frontend (`main`)

**Stack:** React 17, React Router 5, Axios, Bootstrap 5, SweetAlert.

Routes:

| Route | Page |
|-------|------|
| `/` | Home |
| `/login` | Login form |
| `/register` | Registration form |
| `/admin` | Admin master layout |
| `/admin/dashboard` | Dashboard placeholder |
| `/admin/profile` | Profile placeholder |

```bash
cd frontend
npm install
npm start          # http://localhost:3000
```

Axios is configured in `src/App.js`:

```js
axios.defaults.baseURL = "http://localhost:8000/";
axios.defaults.withCredentials = true;
```

## Backend (`laravel8-backend`)

**Stack:** PHP 8, Laravel 8, Sanctum, MySQL.

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate

# create a MySQL database, then set DB_* in .env
php artisan migrate
php artisan serve --host=0.0.0.0 --port=8000
```

The API is served at `http://localhost:8000`. CORS and Sanctum cookies are configured
for the React dev server.

## Project structure (frontend)

```
src/
├── App.js                 # router + axios config
├── routes/routes.js       # admin route table
├── components/
│   ├── frontend/          # Home, Login, Register
│   └── admin/             # Dashboard, Profile
├── layouts/
│   ├── frontend/Navbar.js
│   └── admin/             # MasterLayout, Sidebar, Navbar, Footer
└── assets/admin/          # StartBootstrap SB Admin 2 assets
```

## What to build next

- Product catalogue and product detail pages.
- Cart state and checkout flow.
- Category, order, and payment models in Laravel.
- Sanctum-protected admin endpoints.
- Tests for auth and order placement.

## Credits

The Laravel API follows the **React JS E-commerce with Laravel 8** playlist by
fundaofwebit:
<https://www.youtube.com/playlist?list=PLRheCL1cXHrtT6rOSlab8VzMKBlfL-IEA>

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
