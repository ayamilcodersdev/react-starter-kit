# Laravel + React Starter Kit

![Stack](https://img.shields.io/badge/Stack-PHP%20%2F%20React-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Starter%20kit-0f3cb0?style=flat-square)

[Prerequisites](#prerequisites) · [Walkthrough](#step-by-step-walkthrough) · [File flow](#how-the-files-fit-together) · [Troubleshooting](#troubleshooting)

---

A starter project for building React interfaces backed by Laravel routes and controllers, using Inertia and TypeScript.

## Start locally

Use PHP 8.3 or newer, Composer, and a Node.js version supported by Vite 8. Use a fresh local database only. Check `DB_*` in your local `.env` before running setup, because it runs migrations.

```sh
composer setup
composer dev
```

## Project layout and checks

- `app/`: Laravel application code.
- `resources/`: frontend source.
- `database/`: migrations, factories, and seeders.
- `tests/`: automated PHP tests.
- `composer test`: PHP lint, static analysis, and tests.
- `composer ci:check`: frontend checks plus the PHP test command.

## Prerequisites

Composer, PHP matching `composer.json`, and a Node.js release supported by Vite. Set aside a local-only database.

## Step-by-step walkthrough

1. Clone and enter the repository.
2. Create `.env` from `.env.example` and point the database settings at a fresh local database.
3. Run `composer setup` to install the starter kit and build assets.
4. Run `composer dev` and open the printed local address.
5. Use `npm run types:check` for frontend type checking and `composer ci:check` for the full configured checks.

## How the files fit together

| Path | Role |
| --- | --- |
| [`routes/`](routes/) | Request routing |
| [`app/`](app/) | Server-side application code |
| [`resources/`](resources/) | React and TypeScript frontend |
| [`database/`](database/) | Local database setup and test fixtures |
| [`tests/`](tests/) | Automated coverage |

Work from Laravel routes to the Inertia page or component; the frontend lives under `resources/`. Keep application behavior under `app/` and add regression coverage under `tests/`.

```mermaid
flowchart LR
    B[Browser] --> R[Laravel route]
    R --> P[Inertia page response]
    P --> V[React view in browser]
    A[Vite asset build] --> V
```

## Troubleshooting

<details>
<summary>Common preview and setup issues</summary>

For a blank page, check both the Artisan and Vite terminal output. For platform errors, verify PHP, extensions, Node.js, and Composer against the manifests.

</details>

## Scope and limitations

> [!NOTE]
> Upstream starter-kit docs remain below for framework-level guidance.

## Upstream starter kit

## Introduction

Our React starter kit provides a robust, modern starting point for building Laravel applications with a React frontend using [Inertia](https://inertiajs.com).

Inertia allows you to build modern, single-page React applications using classic server-side routing and controllers. This lets you enjoy the frontend power of React combined with the incredible backend productivity of Laravel and lightning-fast Vite compilation.

This React starter kit utilizes React 19, TypeScript, Tailwind, and the [shadcn/ui](https://ui.shadcn.com) and [radix-ui](https://www.radix-ui.com) component libraries.

## Official Documentation

Documentation for all Laravel starter kits can be found on the [Laravel website](https://laravel.com/docs/starter-kits).

## Contributing

Thank you for considering contributing to our starter kit! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

All contributions to the Starter Kits from now on should be made through [Maestro](https://github.com/laravel/maestro).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## License

The Laravel + React starter kit is open-sourced software licensed under the MIT license.
