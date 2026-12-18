FROM php:8.3.38-cli-alpine

LABEL maintainer="jason@ciandt.com"

COPY --from=composer:2.6.6 /usr/bin/composer /usr/bin/composer
COPY --from=composer:2.6.6 /docker-entrypoint.sh /docker-entrypoint.sh

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_HOME=/tmp \
    COMPOSER_VERSION=2.6.6

RUN apk upgrade --update && apk add \
      7zip \
      bash \
      bzip2-dev \
      git \
      libjpeg-turbo-dev \
      libpng-dev \
      libzip-dev \
      icu-dev \
      mercurial \
      openssh-client \
      patch \
      subversion \
      tini \
      unzip \
      zip \
    && docker-php-ext-configure gd --with-jpeg \
    && docker-php-ext-install bz2 gd pdo pdo_mysql zip intl

WORKDIR /app
ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["composer"]
