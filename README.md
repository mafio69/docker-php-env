# Docker PHP Environment

Shared Docker base images for PHP projects.

## Images

- `mafio69/php-env:8.4-fpm-alpine` - PHP 8.4 with Nginx + PHP-FPM (Alpine)
- `mafio69/php-env:8.4-apache` - PHP 8.4 with Apache (Debian)

## Features

- PHP 8.4
- Composer pre-installed
- Common PHP extensions: pdo, pdo_mysql, mysqli, zip
- GITHUB_TOKEN support for Composer
- Optimized for development

## Usage

### docker-fast-logger
```dockerfile
FROM mafio69/php-env:8.4-fpm-alpine
```

### fast-php-log-viewer
```dockerfile
FROM mafio69/php-env:8.4-apache
```

## Build

Images are automatically built and pushed to Docker Hub via GitHub Actions on push to main/master branch.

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
