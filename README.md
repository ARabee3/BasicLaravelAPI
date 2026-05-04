# APILaravel

Basic Laravel API project for learning authentication, authorization, and CRUD operations with posts.

## Features

- User registration and login with Laravel Sanctum tokens.
- Posts API with create, read, update, and delete endpoints.
- Ownership-based authorization for editing and deleting posts.
- Request validation for auth and post payloads.

## Tech Stack

- Laravel 13
- PHP 8.3+
- Laravel Sanctum
- MySQL or another database supported by Laravel

## Setup

1. Clone the repository.
2. Install PHP dependencies:

```bash
composer install
```

3. Copy the environment file and configure your database:

```bash
cp .env.example .env
php artisan key:generate
```

4. Update the database settings in `.env` and run migrations:

```bash
php artisan migrate
```

5. If you want to build frontend assets, install Node dependencies and build them:

```bash
npm install
npm run build
```

6. Start the application:

```bash
php artisan serve
```

## API Endpoints

All endpoints use the `/api` prefix.

### Authentication

- `POST /api/register`
- `POST /api/login`

### Posts

- `GET /api/posts`
- `GET /api/posts/{post}`
- `POST /api/posts` - requires authentication
- `PUT /api/posts/{post}` - requires authentication
- `PATCH /api/posts/{post}` - requires authentication
- `DELETE /api/posts/{post}` - requires authentication

## Authentication Flow

1. Register a new user with `name`, `email`, `password`, and `password_confirmation`.
2. Log in with `email` and `password`.
3. Use the returned token in the request header:

```http
Authorization: Bearer YOUR_TOKEN_HERE
```

## Post Payloads

### Create post

```json
{
    "title": "My first post",
    "content": "This is a sample post content."
}
```

### Update post

```json
{
    "title": "Updated title",
    "content": "Updated content."
}
```

## Validation Notes

- Registration requires a unique email and a strong password.
- The password must be at least 8 characters and include mixed case, numbers, symbols, confirmation, and an uncompromised password check.
- Post `title` is required and limited to 255 characters.
- Post `content` is required.

## Authorization Rules

- Anyone can view posts.
- Only authenticated users can create posts.
- Only the owner of a post can update or delete it.

## Example Response

```json
{
    "message": "Login successful",
    "access_token": "your-token-here",
    "token_type": "Bearer",
    "user": {
        "id": 1,
        "name": "John Doe",
        "email": "john@example.com"
    }
}
```

## Notes

- If migration or connection errors occur, double-check your `.env` database credentials.
- The API is intended as a learning project and can be expanded with filters, comments, pagination, or tests later.
