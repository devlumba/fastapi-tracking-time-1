kaiser-workingground.ru

# Рабочий проект FastAPI, готовый к deployment'у на reg.ru / любом другом хостинге. 

Немного подробнее написал про сам деплой тут https://ru.stackoverflow.com/a/1625572/776077 .

venv создавать в корневой папке, т.е. на том же уровне где находится requirements.txt
вот корректная иерархия файлов:
![img.png](img.png)

cgibin, .htaaccess - автоматический мусор от reg.ru.

;

hours_app -> SPA с использованием HTMX. Включает в себя создание-изменение-удаление аккаунта, создание-изменение-удаления постов(sesh), листинг этих
постов, поиск этих постов. Аутентификация сделана с нуля с помощью JWT токенов и их сохранении в cookie сайта, работает и на localhost
и в продакшене. Для тестинга и Swagger UI также работает аутентификация с помощью Header'ов. 


Чтобы использовать проект через Swagger UI, достаточно зайти на / ссылку, либо самостоятельно ввести /docs. Чтобы использовать HTMX SPA,
необходимо перейти на /interactions, e.g. kaiser-workingground.ru/interactions. 


hours_app_ru - версия с русским текстом БЕЗ htmx. Для корректной работы необходимо переименовать "hours_app_ru" в "hours_app". 
Очень сильно отстает от актуальной версии сайта. 


p.s. .env file having "DATABASE_URL" is required for script to function with a postgresql database. It is not required for versions before "psql integration".
Example of a proper .env file: 

![img_2.png](img_2.png), 

you'd also need to change ENVIRONMENT to "production" for a proper functionality in production.


PSQL/SQLAlchemy - для SQLAlchemy в `.env` файле ссылка на дб должна быть такая: `DATABASE_URL="sqlite:///database.db"`. 
Для postgresql ссылка такая: `DATABASE_URL="postgresql://USERNAME:PASSWORD@postgres:5432/DBNAME"`.

используя `compose.yaml`(Docker Compose) можно начать работу с postgresql без заморочек. 



# Docker Compose 
## Настройка PostgreSQL

Юзернейм и пароль для датабазы находятся в `/secrets/`. Если вы их там меняете, то необходимо также
поменять их в `.env` Файле.

В случае их изменения, для того чтобы они были применены вам надо будет удалить папку `./data` и переинициализировать
всё приложение, прописав `docker compose down -v` и после этого '`docker compose build --no-cache`, 
потом уже обычный `docker compose up`.

В `.env` файле 2я строка закомментирована, чтобы показать, какая часть адреса чем является(юзернейм, пароль, имя контейнера).
