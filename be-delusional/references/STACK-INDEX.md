# Stack-specific e-commerce optimization prompts

Choose an **application stack**, then optionally a **server stack**. Use only components that the project actually runs. Each file provides `plan`, `execute` and `full` ready-to-copy examples.

## Application stacks

- [WooCommerce / PHP / MySQL or MariaDB](ECOMMERCE-STACKS/01-woocommerce-php-mariadb.md)
- [Next.js / Node.js / PostgreSQL](ECOMMERCE-STACKS/02-nextjs-node-postgres.md)
- [Rust / Tokio / Axum or Actix / SQLx](ECOMMERCE-STACKS/03-rust-commerce.md)
- [Shopify / Hydrogen / Remix](ECOMMERCE-STACKS/04-shopify-hydrogen.md)
- [Medusa or Vendure / TypeScript / Node.js](ECOMMERCE-STACKS/05-medusa-vendure-typescript.md)
- [Laravel / PHP / SQL](ECOMMERCE-STACKS/06-laravel-php.md)
- [Django or FastAPI / Python](ECOMMERCE-STACKS/07-django-fastapi-python.md)
- [Go / Gin, Fiber or net/http](ECOMMERCE-STACKS/08-go-commerce.md)
- [Java or Kotlin / Spring Boot](ECOMMERCE-STACKS/09-java-spring.md)
- [C# / ASP.NET Core](ECOMMERCE-STACKS/10-aspnet-core.md)
- [Ruby on Rails](ECOMMERCE-STACKS/11-ruby-rails.md)
- [Nuxt / Vue / Nitro](ECOMMERCE-STACKS/12-nuxt-vue.md)
- [Elixir / Phoenix / LiveView](ECOMMERCE-STACKS/13-elixir-phoenix.md)

## Server stacks

- [Nginx + PHP-FPM + MariaDB + Redis](SERVER-STACKS/01-nginx-php-fpm-mariadb-redis.md)
- [Nginx + Node.js + PostgreSQL](SERVER-STACKS/02-nginx-node-postgres.md)
- [Nginx + Rust + PostgreSQL](SERVER-STACKS/03-nginx-rust-postgres.md)
- [Caddy / Traefik / HAProxy / Envoy](SERVER-STACKS/04-proxy-caddy-traefik-haproxy-envoy.md)
- [Docker / Compose](SERVER-STACKS/05-docker-compose.md)
- [Kubernetes / Ingress / HPA](SERVER-STACKS/06-kubernetes.md)
- [Cloudflare / AWS](SERVER-STACKS/07-cloudflare-aws.md)
- [PostgreSQL / PgBouncer / Redis](SERVER-STACKS/08-postgres-pgbouncer-redis.md)
- [Observability / OpenTelemetry / Prometheus / k6](SERVER-STACKS/09-observability-load-testing.md)

## Stack combinations

- **WooCommerce** → WooCommerce/PHP guide + Nginx/PHP-FPM/MariaDB/Redis guide (if those services exist).
- **Next.js + Node.js + PostgreSQL** → Next.js guide + Nginx/Node/Postgres guide (if Nginx is used).
- **Rust** → Rust guide + Nginx/Rust/Postgres guide, or whichever proxy/database actually exists.
- **Docker / Kubernetes / Cloudflare / Redis** → Only add infrastructure guides when these components are genuinely deployed.

**Important:** Never mix PHP-FPM tuning with Node event-loop tuning or Rust Tokio tuning. Different frameworks using the same language still require separate strategies. For cloud or managed environments, respect what the provider controls.

For the original six engineering modules and 25 previously authored examples, see [README.md](README.md) and [READY-TO-COPY-EXAMPLES.md](READY-TO-COPY-EXAMPLES.md).
