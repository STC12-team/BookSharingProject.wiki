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