# Laravel 12 on Docker, with a queue worker and a CI pipeline to AWS ECR

A Laravel application containerised the way a small production service would be: a PHP-FPM
application image, a **separate** queue-worker image managed by Supervisor, Nginx in front of
PHP-FPM, MySQL behind, and a GitHub Actions workflow that builds the image and pushes it to
Amazon ECR.

The Laravel code itself is the stock skeleton. The work in this repo is everything around it:
two purpose-built images, an Nginx server block that talks FastCGI to the app container, probe
endpoints for Kubernetes-style health checks, and an image build-and-push pipeline.

## Stack

| Piece | Version / image | Where |
| --- | --- | --- |
| Application | Laravel 12 (`laravel/framework ^12.0`), PHP 8.2 | `composer.json`, `Dockerfile` |
| App runtime | `php:8.2-fpm`, running as `www-data` | `Dockerfile` |
| Queue worker | `php:8.2-fpm` + Supervisor + Redis extension | `Dockerfile.queue-worker` |
| Web server | `nginx:1.25-alpine`, FastCGI to `app:9000` | `docker-compose.yml`, `default.conf` |
| Database | `mysql:8` | `docker-compose.yml` |
| Redis client | `predis/predis ^2.2` | `composer.json` |
| CI | GitHub Actions to Amazon ECR | `.github/workflows/build-and-push-ecr.yml` |

## Layout

```
Dockerfile                       # app image (php-fpm)
Dockerfile.queue-worker          # worker image (php-fpm + supervisor + redis ext)
docker-compose.yml               # app, worker, nginx, mysql
default.conf                     # nginx server block (FastCGI)
supervisord.conf                 # supervisor main config (worker image)
laravel-worker.conf              # supervisor program: artisan queue:work
app/Jobs/DemoJob.php             # sample queue job (logs a message)
routes/health.php                # /health/live, /health/ready, /health/startup
routes/web.php                   # loads routes/health.php
.github/workflows/build-and-push-ecr.yml
```

## How it is containerised

**App image (`Dockerfile`).** Starts from `php:8.2-fpm`, installs the system libraries the app
needs and the `pdo` / `pdo_mysql` PHP extensions, copies `composer.json` and `composer.lock`
before the rest of the code so the dependency layer is cached, installs Composer and runs
`composer install --no-dev --optimize-autoloader`, creates the Laravel cache directories, then
drops to `www-data`. Its command is `php-fpm`, so the container only speaks FastCGI on port
9000; nothing is served to the outside world by this container directly.

**Queue-worker image (`Dockerfile.queue-worker`).** Same PHP 8.2 base, plus Supervisor and the
Redis PHP extension (installed with `pecl`). It installs the app the same way, clears the config
and route caches, and copies two Supervisor files into the image:

- `supervisord.conf` runs Supervisor in the foreground (`nodaemon=true`) and includes
  `/etc/supervisor/conf.d/*.conf`.
- `laravel-worker.conf` defines one program, `laravel-worker`, that runs
  `php artisan queue:work --sleep=3 --tries=3 --timeout=90` with `autostart` and `autorestart`,
  logging to stdout/stderr.

The container command is `supervisord -n -c /etc/supervisord.conf`, so Supervisor is PID 1 and
restarts the worker if it dies. Running the worker as its own image and container means queue
throughput can be scaled independently of web traffic.

**Nginx (`default.conf`).** `server_name localhost`, document root `/var/www/public`, requests
falling through to `index.php` with `try_files`, `fastcgi_pass app:9000` (the Compose service
name is the hostname), and a 30-day cache header for static assets.

**Compose (`docker-compose.yml`).** Four services:

- `app` builds `Dockerfile`, exposes 9000 to the Compose network only, waits on `mysql`.
- `worker` builds `Dockerfile.queue-worker`, waits on `mysql`.
- `nginx` uses `nginx:1.25-alpine`, publishes `8000:80`, mounts the repo at `/var/www` and
  `default.conf` into `/etc/nginx/conf.d/`, waits on `app`.
- `mysql` uses `mysql:8` with `MYSQL_ROOT_PASSWORD=root` and `MYSQL_DATABASE=laravel`,
  publishes `3306:3306`.

## Health endpoints

`routes/health.php` (loaded from `routes/web.php`) defines three probe endpoints, written for
Kubernetes liveness/readiness/startup probes but usable with plain `curl`:

| Endpoint | Checks | Status codes |
| --- | --- | --- |
| `GET /health/live` | returns `status: alive` and a timestamp | 200 |
| `GET /health/ready` | database connection, Redis (skipped unless cache/session driver is redis), cache write+read+delete, storage writable, environment info | 200 when everything passes, 503 otherwise |
| `GET /health/startup` | config loaded, routes loaded (with a route count), core services bound | 200 when started, 503 otherwise |

Laravel's own `/up` health route is also enabled in `bootstrap/app.php`.

`app/Jobs/DemoJob.php` is a small sample job that writes a log line; nothing dispatches it
automatically (see the local run steps below if you want to watch the worker pick something up).

## CI: build and push to Amazon ECR

`.github/workflows/build-and-push-ecr.yml` runs on every push to `main` or `master`, and can be
started by hand (`workflow_dispatch`) with an optional `tag_suffix` input.

1. Checkout, then configure AWS credentials from the `AWS_ACCESS_KEY_ID` and
   `AWS_SECRET_ACCESS_KEY` repository secrets, in region `us-east-1`.
2. Log in to Amazon ECR (`aws-actions/amazon-ecr-login`).
3. Generate the image tag as `YYYYmmdd-HHMMSS-<short sha>`, plus the optional suffix.
4. Build the image with the repo root as context, tag it with that tag and `latest`.
5. Push both tags to the ECR repository named `laravel-app-k8s` (set in the workflow `env`).
6. Send a `repository_dispatch` (`laravel-docker-updated`) carrying the new image reference to
   `<owner>/k8s-distributed-laravel`, authenticated with the `GITOPS_REPO_TOKEN` secret, so a
   separate GitOps repository can bump the deployment and Argo CD can sync it.
7. Write a summary of image, tag and registry to the Actions job summary.

The workflow only builds the **app** image; the queue-worker image is not built or pushed here.
The GitOps repository it dispatches to is not part of this repo, so that last step needs a repo
named `k8s-distributed-laravel` and a token with permission to dispatch to it. There are no
Kubernetes manifests in this repository: it stops at "image published".

## Run it locally

Prerequisites: Docker with Compose v2.

1. Create the environment file from the example and point it at the Compose MySQL service:

   ```bash
   cp .env.example .env
   ```

   In `.env` set:

   ```
   APP_ENV=local
   APP_DEBUG=true
   APP_URL=http://localhost:8000
   DB_CONNECTION=mysql
   DB_HOST=mysql
   DB_PORT=3306
   DB_DATABASE=laravel
   DB_USERNAME=root
   DB_PASSWORD=root
   ```

   `DB_HOST=mysql`, the database name and the password have to match the `mysql` service in
   `docker-compose.yml`, which is why they differ from the example file's defaults.

2. Build and start the stack:

   ```bash
   docker compose up -d --build
   ```

3. Put the env file inside both PHP containers. `.env` is listed in `.dockerignore`, so it is
   deliberately not baked into the images; the containers need their own copy:

   ```bash
   docker compose cp .env app:/var/www/.env
   docker compose cp .env worker:/var/www/.env
   docker compose exec -u root app chown www-data:www-data /var/www/.env
   docker compose exec -u root worker chown www-data:www-data /var/www/.env
   docker compose exec app php artisan key:generate
   docker compose exec app php artisan migrate
   ```

4. Open <http://localhost:8000> and check the probes:

   ```bash
   curl -s localhost:8000/health/live
   curl -s localhost:8000/health/ready
   ```

5. Watch the queue worker do something. The default `QUEUE_CONNECTION` in `.env.example` is
   `database`, so jobs go into the `jobs` table (created by the migration above) and the worker
   container picks them up:

   ```bash
   docker compose exec app php artisan tinker --execute="dispatch(new App\Jobs\DemoJob('hello from the queue'));"
   docker compose exec worker tail -n 20 storage/logs/laravel.log
   ```

6. Stop everything:

   ```bash
   docker compose down
   ```

## Notes and limitations

- The Compose file passes no environment variables to `app` or `worker`, and there is no
  `env_file` entry, which is why step 3 copies `.env` in by hand. Adding
  `env_file: .env` to both services is the tidier fix if you are editing the file anyway.
- MySQL data is not on a named volume, so it is lost on `docker compose down`. Add a volume if
  you want the data to survive.
- There is no Redis service in the Compose file. The worker image installs the Redis extension
  and `predis` is a dependency, so switching `QUEUE_CONNECTION` / `CACHE_STORE` to Redis is a
  service definition away, but as committed the database driver is what runs.
- `depends_on` uses the short form (start order only, no health conditions), and no service
  declares a healthcheck.
- The app container runs `php-fpm` with no code volume, so PHP changes need a rebuild. Nginx
  mounts the repo from the host for static files.
