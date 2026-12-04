# WOW-BE Installation Guide

## OAuth configuration

### Google

Documentation: <https://developers.google.com/identity/oauth2/web/guides/get-google-api-clientid>

1. Go to the Google Console: <https://console.cloud.google.com/>
1. Create a new project: <https://console.cloud.google.com/projectcreate>
1. Go to <https://console.cloud.google.com/apis/credentials>
1. Click on "Create Credentials" and select "OAuth client ID".
1. Select "Web application" as the application type.
1. Add the following authorized redirect URIs:
   - `http://localhost:8000/auth/google/callback`
   - `https://your-domain.com/auth/google/callback`
1. Click "Create" and copy the Client ID and Client Secret.

### GitHub

Documentation: <https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app>

1. Go to the your Developer settings: <https://github.com/settings/developers>
1. Click on "New OAuth App".
1. Fill in the application name, homepage URL, and description.
1. Set the authorization callback URL to:
   - `http://localhost:8000/auth/github/callback`
   - `https://your-domain.com/auth/github/callback`
1. Click "Register application" and copy the Client ID and Client Secret.

## Deploy

Copy the `.env.example` file to `.env` and set your environment variables accordingly.

Then run the following command to start the Docker containers:

```bash
docker compose up --force-recreate --detach
```

This will pull the latest **released** image from [GitHub Packages](https://github.com/KMI-IRM/wowbe/pkgs/container/wowbe). The latest released image is automatically built by [GitHub Actions](https://github.com/KMI-IRM/wowbe/actions/workflows/docker.yml?query=event%3Arelease).

If you want to use the latest **built** image, you can replace the `:latest` tag by `:master` in `docker-compose.yml` file. The latest built image is automatically built by [GitHub Actions](https://github.com/KMI-IRM/wowbe/actions/workflows/docker.yml?query=event%3Apush).

If you want to build the image yourself, see "Development > Use Docker Compose" paragraph below.

## Development

### Use PHP Built-in Server

Copy the `.env.example` file to `.env` and set your environment variables accordingly.

Then run the following command to start the PHP built-in server:

```bash
php artisan dev
```

> [!NOTE]
> If you want to display your branch name in the sidebar when running locally, run the following command:
> ```bash
> VITE_BUILD_TAG=$(git branch --show-current) php artisan dev
> ```

More documentation about the Dev Command is available here: <https://laravel.com/framework/docs/artisan#the-dev-command>

### Use Docker

#### Use pre-built Docker container

We publish a Docker image in the GitHub Container Registry: <https://github.com/KMI-IRM/wowbe/pkgs/container/wowbe>

Copy the `.env.example` file to `.env` and set your environment variables accordingly.

Then run the following command to pull and run the Docker container:

```bash
docker run --publish 8000:8000 --env-file .env --detach ghcr.io/kmi-irm/wowbe:latest
```

#### Build Docker container locally

Copy the `.env.example` file to `.env` and set your environment variables accordingly.

Then run the following command to build and run the Docker container:

```bash
docker build --tag wowbe .
docker run --publish 8000:8000 --env-file .env --detach wowbe
```

> [!NOTE]
> If you want to display your branch name in the sidebar when running locally, run the following commands:
> ```bash
> docker build --build-arg "VITE_BUILD_TAG=$(git branch --show-current)" --tag wowbe .
> docker run --publish 8000:8000 --env-file .env --detach wowbe
> ```

### Use Docker Compose

Copy the `.env.example` file to `.env` and set your environment variables accordingly.

Then run the following command to start the Docker containers:

```bash
docker compose up --build --force-recreate --detach
```

> [!NOTE]
> If you want to display your branch name in the sidebar when running locally, run the following command:
> ```bash
> VITE_BUILD_TAG=$(git branch --show-current) docker compose up --build --force-recreate --detach
> ```

> [!TIP]
> If you want to run it with a PostgreSQL database, you can use the `docker-compose-local.yml` file:
>
> ```bash
> docker compose -f docker-compose-local.yml up --build --force-recreate --detach
> ```

## Setup PostgreSQL database

```bash
php artisan migrate
php artisan optimize
```

If you need some sample data, you can run:

```bash
php artisan db:seed
```
