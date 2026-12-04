# Задание 2. Установка composer

## Содержимое файла composer.json:
```json
{
    "name": "kseenina/lrv-homeworks-001-intro",
    "description": "Домашнее задание по Composer",
    "authors": [
        {
            "name": "Ksenia Timokhina",
            "email": "kseenina@gmail.com"
        }
    ],
    "require": {},
    "require-dev": {
        "psr/log": "*"
    }
}
```

## Ответы на вопросы:

### В чем разница между файлами composer.json и composer.lock ?
composer.json содержит описание проекта и список его зависимостей, а composer.lock описывает версии, источники и другую необходимую информацию для установки пакетов, описанных в composer.json

### В чем разница между директивами require-dev и require внутри файла composer.json?
require указывает на зависимости, без которых проект не будет работать, а require-dev - на те, которые нужны только для разработки

### В чем разница между запуском команды composer install и composer update?
composer install читает номера версий из файла composer.lock и устанавливает именно те версии пакетов, что указаны в нем, а composer update устанавливает максимально новые совместимые версии пакетов, указанных в файле composer.json и переписывает файл composer.lock

# Задание 3. Установка Laravel

## Ответы на вопросы:

### Перечислите список composer-пакетов, которые использует фреймворк Laravel после установки.
```text
brick/math
carbonphp/carbon-doctrine-types
dflydev/dot-access-data
doctrine/inflector
doctrine/lexer
dragonmantank/cron-expression
egulias/email-validator
fakerphp/faker
filp/whoops
fruitcake/php-cors
graham-campbell/result-type
guzzlehttp/guzzle
guzzlehttp/promises
guzzlehttp/psr7
guzzlehttp/uri-template
hamcrest/hamcrest-php
laravel/agent-detector
laravel/framework
laravel/pail
laravel/pao
laravel/pint
laravel/prompts
laravel/serializable-closure
laravel/tinker
league/commonmark
league/config
league/flysystem
league/flysystem-local
league/mime-type-detection
league/uri
league/uri-interfaces
mockery/mockery
monolog/monolog
myclabs/deep-copy
nesbot/carbon
nette/schema
nette/utils
nikic/php-parser
nunomaduro/collision
nunomaduro/termwind
phar-io/manifest
phar-io/version
phpoption/phpoption
phpunit/php-code-coverage
phpunit/php-file-iterator
phpunit/php-invoker
phpunit/php-text-template
phpunit/php-timer
phpunit/phpunit
psr/clock
psr/container
psr/event-dispatcher
psr/http-client
psr/http-factory
psr/http-message
psr/log
psr/simple-cache
psy/psysh
ramsey/collection
ramsey/uuid
sebastian/cli-parser
sebastian/comparator
sebastian/complexity
sebastian/diff
sebastian/environment
sebastian/exporter
sebastian/global-state
sebastian/lines-of-code
sebastian/object-enumerator
sebastian/object-reflector
sebastian/recursion-context
sebastian/type
sebastian/version
staabm/side-effects-detector
symfony/clock
symfony/console
symfony/css-selector
symfony/deprecation-contracts
symfony/error-handler
symfony/event-dispatcher
symfony/event-dispatcher-contracts
symfony/finder
symfony/http-foundation
symfony/http-kernel
symfony/mailer
symfony/mime
symfony/polyfill-ctype
symfony/polyfill-deepclone
symfony/polyfill-intl-grapheme
symfony/polyfill-intl-idn
symfony/polyfill-intl-normalizer
symfony/polyfill-mbstring
symfony/polyfill-php80
symfony/polyfill-php82
symfony/polyfill-php84
symfony/polyfill-php85
symfony/polyfill-php86
symfony/polyfill-time
symfony/process
symfony/routing
symfony/service-contracts
symfony/string
symfony/translation
symfony/translation-contracts
symfony/uid
symfony/var-dumper
theseer/tokenizer
tijsverkoyen/css-to-inline-styles
vlucas/phpdotenv
voku/portable-ascii
```

### Изучите директорию config и опишите какие файлы хранятся в этой директории.
- app.php - общие настройки;
- auth.php - настройки аутентификации;
- cache.php - настройки кэша;
- database.php - настройки баз данных;
- filesystems.php - настройки работы с файлами;
- logging.php - настройки логов;
- mail.php - настройки работы с электронной почтой;
- queue.php - настройки отложенных задач;
- services.php - настройки внешних сервисов;
- session.php - настройки сессий.

### В какой директории хранятся основные файлы (классы) с бизнес-логикой приложения?
Основные файлы(классы) с бизнес-логикой приложения находятся в директории app.
