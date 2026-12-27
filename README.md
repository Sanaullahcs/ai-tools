# ai-tools

A web app for an AI tools product: a Vue front end with a chat screen and account flows, backed by a Laravel API for authentication.

## What's inside

- **Marketing pages**: home, about, use cases, team, blog and contact
- **Chat page** at `/chat`
- **Account flows**: sign up, sign in and password reset
- **Auth API**: register, login, logout and reset-password endpoints secured with Laravel Passport

## Stack

| Part | Tech |
|:--|:--|
| Front end | Vue 2.7, Vue Router, BootstrapVue, Swiper |
| Back end | Laravel 11, PHP 8.2, Laravel Passport |

## Getting started

### Back end

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan passport:install
php artisan serve
```

### Front end

```bash
cd frontend
npm install
npm run dev      # dev server with hot reload
npm run build    # production build
```

## API

| Method | Endpoint | Purpose |
|:--|:--|:--|
| POST | `/api/register` | Create an account |
| POST | `/api/login` | Sign in and receive a token |
| POST | `/api/reset-password` | Reset a password |
| POST | `/api/logout` | Sign out |

## Structure

| Path | Purpose |
|:--|:--|
| `frontend/src/pages` | Page components |
| `frontend/src/components` | Shared layout and page components |
| `frontend/src/router` | Route definitions |
| `backend/app` | Controllers and models |
| `backend/routes/api.php` | API routes |
