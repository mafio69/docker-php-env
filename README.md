# Docker PHP Environment

Shared Docker base images for PHP projects. Centralized configuration for consistent development environments across multiple projects.

## Images

- `mafio69/php-env:8.4-fpm-alpine` - PHP 8.4 with Nginx + PHP-FPM (Alpine Linux)
- `mafio69/php-env:8.4-apache` - PHP 8.4 with Apache (Debian)

## Features

- **PHP 8.4** - Latest stable PHP version
- **Composer** - Pre-installed and configured
- **Common Extensions** - pdo, pdo_mysql, pdo_sqlite, mysqli, zip, sockets, pcntl, ssh2
- **Development Tools** - Git, unzip, bash, curl, SSH clients
- **GITHUB_TOKEN Support** - For Composer private repositories
- **Optimized for Development** - Small Alpine images for fpm-alpine, full Debian for apache
- **SSH Support** - Full SSH2 extension for remote connections

## Architecture

This repository provides base images that are used by:
- `docker-fast-logger` - Full development suite with Nginx + PHP-FPM
- `fast-php-log-viewer` - Standalone log viewer with Apache

**Benefits:**
- Single source of truth for PHP environment configuration
- One change updates all dependent projects
- Automated builds via GitHub Actions
- Consistent development experience across projects

## Usage

### In Your Dockerfile

Use the `ARG BASE_IMAGE` pattern to allow customization:

```dockerfile
ARG BASE_IMAGE=mafio69/php-env:8.4-fpm-alpine
FROM ${BASE_IMAGE}

# Your custom configuration
COPY . /var/www/html
```

### Build with Custom Base Image

```bash
docker build --build-arg BASE_IMAGE=mafio69/php-env:8.4-fpm-alpine -t my-app .
```

## Configuration

### Environment Variables

Base images support the following build argument:

- `GITHUB_TOKEN` - GitHub personal access token for Composer (optional)

```bash
docker build --build-arg GITHUB_TOKEN=your_token -t my-app .
```

### Image Tags

Images are tagged with format: `{DOCKER_HUB_USER}/{DOCKER_HUB_REPO}:{PHP_VERSION}-{VARIANT}`

- `mafio69/php-env:8.4-fpm-alpine`
- `mafio69/php-env:8.4-apache`

## Automated Builds

Images are automatically built and pushed to Docker Hub via GitHub Actions when:

- Code is pushed to `main` or `master` branch
- Pull requests are created (build only, no push)

### GitHub Actions Configuration

The workflow uses environment variables defined in `.env.example`:

```bash
DOCKER_HUB_USER=mafio69
DOCKER_HUB_REPO=php-env
PHP_VERSION=8.4
```

Secrets required in GitHub repository:
- `DOCKER_HUB_USER` - Docker Hub username
- `DOCKER_HUB_PASS` - Docker Hub password or access token

## Manual Build

```bash
# Build fpm-alpine
docker build -f Dockerfile.fpm-alpine -t mafio69/php-env:8.4-fpm-alpine .

# Build apache
docker build -f Dockerfile.apache -t mafio69/php-env:8.4-apache .

# Push to Docker Hub
docker push mafio69/php-env:8.4-fpm-alpine
docker push mafio69/php-env:8.4-apache
```

## Image Variants

### fpm-alpine
- **Base:** Alpine Linux
- **Web Server:** Nginx + PHP-FPM
- **Size:** ~150MB
- **Use Case:** Production deployments, resource-constrained environments
- **Additional Tools:** Supervisor, SSH, SQLite, Linux headers
- **PHP Extensions:** pdo, pdo_mysql, pdo_sqlite, mysqli, zip, sockets, pcntl, ssh2

### apache
- **Base:** Debian
- **Web Server:** Apache with mod_rewrite and mod_ssl
- **Size:** ~500MB
- **Use Case:** Development, compatibility testing
- **Additional Tools:** Xdebug, SSL certificates
- **PHP Extensions:** pdo, pdo_mysql, pdo_sqlite, mysqli, zip, ssh2

## Troubleshooting

### Image Not Found

If you get `image not found` error:

1. Check if GitHub Actions completed successfully
2. Verify Docker Hub credentials in repository secrets
3. Manually build the image locally

### Version Updates

To update PHP version:

1. Update `PHP_VERSION` in `.github/workflows/docker-push.yml`
2. Update `PHP_VERSION` in `.env.example`
3. Push changes to trigger new build
4. Update dependent projects to use new tag

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT
