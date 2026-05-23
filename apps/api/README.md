# @mozdev/api (Laravel Backend)

This is the API backend of the **mozdev-platform**, built with **Laravel**.

## Initial Architecture & Technical Stack
*   **Framework**: Laravel
*   **Database**: MySQL / MariaDB
*   **Search Engine**: Meilisearch
*   **Realtime**: Laravel Reverb + WebSockets
*   **Caching & Queue**: Redis

## Folder Structure (Laravel standard inside monorepo)
The folder structure inside this package will follow standard Laravel conventions:
*   `app/` - Core PHP application logic (Models, Controllers, Providers, etc.)
*   `config/` - Configuration files
*   `database/` - Migrations, factories, and seeders
*   `routes/` - API and Console routes
*   `tests/` - PHPUnit/Pest automated tests
