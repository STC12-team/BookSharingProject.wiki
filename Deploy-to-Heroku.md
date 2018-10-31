Небольшой мануал как деплоить проект на Heroku силами Travis:
### **Создаем аккаунт на Heroku** 
Бесплатно есть возможность создать приватный профиль. Для команды требует привязывать карту. Не наш метод)

### Создаем приложение
с pipeline у меня не взлетело, но если есть опыт, поделитесь в комментариях
Запоминаем название приложения, связываем его с гитхаб
Можно добавить плагин Heroku postgress он генерит УРЛ который содержит следующую маску  
`postgres://{user}:{password}@{hostname}:{port}/{database-name}`
Создаем переменные под свои нужды (user, password, database-name)
Переходим в https://dashboard.heroku.com/account запоминаем API Key (кнопка Reveal его отобразит)

### Теперь немного магии в проекте
Создаем Procfile файл и кладем его в корень проекта
Содержимое 
***

`web: java -jar build/server/webapp-runner-*.jar --port $PORT build/libs/*.war`

***

В travis.yml добавляем следующие строчки

***

`deploy:
  provider: heroku
  app: YOUR_APP_NAME
  on:
      branch:
      - master
  api_key:
      secure: $HEROKU_API_KEY
`

***

В файле build.gradle добавляем следующие строчки
* `apply from: 'https://raw.github.com/gretty-gradle-plugin/gretty/master/pluginScripts/gretty.plugin'` 
* в depency добавляем `compile 'com.github.jsimone:webapp-runner:8.5.11.3'`
* и добавляем stage 

task stage() {
     dependsOn clean, war
 }
 war.mustRunAfter clean

 task copyToLib(type: Copy) {
     into "$buildDir/server"
     from(configurations.compile) {
        include "webapp-runner*"
     }
 }

 stage.dependsOn(copyToLib)

Идем в Travis, и добавляем HEROKU_API_KEY в Variables, главное не нажимать кнопку отображать в консоли, тогда тревис сам зашифрует все как надо 

Пушим и наблюдаем как все деплоится 




