# Задание 2. Установка composer

## Содержимое файла composer.json:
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

## Ответы на вопросы:

### В чем разница между файлами composer.json и composer.lock ?
composer.json содержит описание проекта и список его зависимостей, а composer.lock описывает версии, источники и другую необходимую информацию для установки пакетов, описанных в composer.json

### В чем разница между директивами require-dev и require внутри файла composer.json?
require указывает на зависимости, без которых проект не будет работать, а require-dev - на те, которые нужны только для разработки

### В чем разница между запуском команды composer install и composer update?
composer install читает номера версий из файла composer.lock и устанавливает именно те версии пакетов, что указаны в нем, а composer update устанавливает максимально новые допустимые версии пакетов и переписывает файл composer.lock
