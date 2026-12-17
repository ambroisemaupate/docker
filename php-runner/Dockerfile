ARG PHP_VERSION=8.4.27
ARG DISTRIB="bookworm"
ARG COMPOSER_VERSION=2.11.2
ARG UID=1000
ARG GID=1000
ARG REDIS_VERSION=6.3.0
ARG INSTALL_PHP_EXTENSIONS_VERSION=2.13.2
ARG XDEBUG_VERSION=3.5.3
ARG EXTENSIONS="php-amqp/php-amqp@v2.2.0 krakjoe/apcu@v5.1.28 bcmath bz2 calendar dba exif gd gettext gmp Imagick/imagick@3.8.1 php/pecl-mail-imap@1.0.3 intl ldap mysqli opcache pcntl krakjoe/pcov@v1.0.12 pdo pdo_dblib pdo_mysql pdo_pgsql pgsql php/pecl-text-pspell@1.0.1 shmop snmp soap tidy xsl zip"

FROM php:${PHP_VERSION}-cli-${DISTRIB} AS php-runner
LABEL org.opencontainers.image.authors="Ambroise Maupate <ambroise@rezo-zero.com>"

ARG UID
ARG GID
ARG COMPOSER_VERSION
ARG REDIS_VERSION
ARG INSTALL_PHP_EXTENSIONS_VERSION
ARG XDEBUG_VERSION
ARG EXTENSIONS

ENV TIMEZONE="Europe/Paris"

SHELL ["/bin/bash", "-e", "-o", "pipefail", "-c"]

# Install PIE (PHP Installer for Extensions)
COPY --from=ghcr.io/php/pie:1.5.5-bin /pie /usr/bin/pie

RUN <<EOF
apt-get --quiet update
apt-get --quiet --yes --purge --autoremove upgrade
# Packages - System
apt-get --quiet --yes --no-install-recommends --verbose-versions install \
    less \
    sudo \
    git
rm -rf /var/lib/apt/lists/*

# User
addgroup --gid ${GID} php
adduser --home /home/php --shell /bin/bash --uid ${UID} --gecos php --ingroup php --disabled-password php
echo "php ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/php

# Php extensions
curl -sSLf  https://github.com/mlocati/docker-php-extension-installer/releases/download/${INSTALL_PHP_EXTENSIONS_VERSION}/install-php-extensions \
    --output /usr/local/bin/install-php-extensions
chmod +x /usr/local/bin/install-php-extensions
# pear.php.net is unreliable: install PEAR from its GitHub mirror when the image lacks pecl (PHP 8.6+)
if ! command -v pecl >/dev/null; then
    curl -sSLf https://raw.githubusercontent.com/pear/pearweb_phars/master/install-pear-nozlib.phar --output /tmp/pear.phar
    php /tmp/pear.phar -d "$(php-config --prefix)/lib/php" -b "$(php-config --prefix)/bin"
    rm /tmp/pear.phar
fi
install-php-extensions @composer-${COMPOSER_VERSION} ${EXTENSIONS}
# phpredis from GitHub (pecl.php.net is unreliable), with liblzf submodule
# REDIS_VERSION can be a tag or a commit
git init --quiet /tmp/phpredis
git -C /tmp/phpredis fetch --quiet --depth 1 https://github.com/phpredis/phpredis.git ${REDIS_VERSION}
git -C /tmp/phpredis checkout --quiet FETCH_HEAD
git -C /tmp/phpredis submodule --quiet update --init --depth 1
# ponytail: install-php-extensions 2.13.2 does not know the phpser option of phpredis develop
# and shifts its answers, drop this line once it handles it
sed -i '/enable-redis-phpser/d' /tmp/phpredis/package.xml
install-php-extensions /tmp/phpredis
rm -rf /tmp/phpredis

# Required for PHPUnit coverage reports
pie install xdebug/xdebug:${XDEBUG_VERSION}
EOF

COPY --link etc/php/conf.d /usr/local/etc/php/conf.d
COPY --link entrypoint.sh /entrypoint.sh

RUN ln -sf ${PHP_INI_DIR}/php.ini-development ${PHP_INI_DIR}/php.ini

WORKDIR /app

ENTRYPOINT ["/entrypoint.sh"]
CMD ["php", "-a"]
