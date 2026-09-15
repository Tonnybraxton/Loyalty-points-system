# Loyalty Points System

A PHP and CodeIgniter 4 project for customer registration, purchase records, loyalty points, and reward redemption.

## Repository format

The application source is currently stored in [ci-news.zip](ci-news.zip). Extract it locally to inspect the `ci-news` application directory. The archive includes application code, dependency manifests, database migrations, tests, and bundled dependencies.

## Source guide inside the archive

| Path | Contents |
| --- | --- |
| `ci-news/app/Controllers` | Customer, dashboard, login, purchase, search, and redemption controllers |
| `ci-news/app/Models` | Customer, search, and transaction models |
| `ci-news/app/Database/Migrations` | Database migration files |
| `ci-news/app/Views` | Application templates |
| `ci-news/composer.json` | PHP and framework requirements |
| `ci-news/public` | Web entry point |
| `ci-news/tests` | Test scaffolding |

## Local setup outline

1. Extract `ci-news.zip` and enter `ci-news`.
2. Use a PHP version satisfying `composer.json`, Composer, and the required PHP extensions.
3. Review the bundled environment configuration, set your own local database details, and install the locked dependencies with `composer install`.
4. Review the migration files before applying them to a fresh development database.
5. Start the development server with `php spark serve` after database setup.

The archive has been inspected for documentation; a fresh installation and migration run have not been verified. The bundled README describes the underlying CodeIgniter starter.

## Development status

This is an archived source snapshot in ZIP format. Publishing a reviewed, unpacked source tree would make the application easier to browse, maintain, and test on GitHub.

## Contributing

Include the relevant file path inside the archive, reproduction steps, and the PHP/database versions used. Keep real credentials and customer records out of changes.

## License

The archive includes `ci-news/LICENSE` and dependency notices. Consult those existing files for their terms.
