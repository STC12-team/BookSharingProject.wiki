# Запуск сервера postgres локально в docker контейнере
0. Скачать и установить версию Docker для своей ОС
1. Выполнить `docker run --name postgres -e POSTGRES_PASSWORD=secret -d -p 5432:5432 postgres`, при первом запуске, если образ никогда не скачивался, это может занять некоторое время - docker его скачает и запустит.
2. Подключится к контейнеру `docker exec -it postgres psql -c 'create database book_sharing_project;' -U postgres book_sharing_project`, будет предложенно ввести пароль, используйте указанный в `POSTGRES_PASSWORD` на предыдущем шаге. Если база уже созданна, флаг `-c` и его парраметры не нужны. (`docker exec -it postgres psql -U postgres book_sharing_project`)

Команда `docker ps` покажет список запущенных контейнеров и информацию о них.

# Как развернуть проект у себя
0. У вас должно быть установлено в системе: jre, postgresql, git.
1. Склонируйте проект: `git clone https://github.com/STC12-team/BookSharingProject.git`
1. Создайте базу данных: `psql -c 'create database book_sharing_project;' -U postgres`
1. Создайте и заполните файл gradle.properties, взяв за основу gradle.properties.example в корневой папке проекта
1. Запустите `./gradlew assemble; ./gradlew clean build; ./gradlew update` из корневой папки проекта


# The seven rules of a great git commit message

Source: http://chris.beams.io/posts/git-commit/#seven-rules

1. Separate subject from body with a blank line
1. Limit the subject line to 50 characters
1. Capitalize the subject line
1. Do not end the subject line with a period
1. Use the imperative mood in the subject line
1. Wrap the body at 72 characters
1. Use the body to explain what and why vs. how