Запуск приложения BookMyMovie
Запуск через командную строку

Перейдите в папку проекта и выполните следующие команды:

cd BookMyMovie
./mvnw package
java -jar target/*.jar

Или можно запустить напрямую через Maven с использованием Spring Boot плагина:

cd BookMyMovie
./mvnw spring-boot:run
Запуск через IDE (IntelliJ IDEA)

В главном меню выберите File → Open

Откройте папку BookMyMovie, которую вы клонировали ранее

Найдите класс ReservationsApplication

Нажмите правой кнопкой мыши и выберите Run

После запуска приложение будет доступно по адресу:

http://localhost:8080/movies
Запуск через Docker

Docker должен быть предварительно установлен.

Выполните следующие команды:

cd BookMyMovie
docker build -t bookmymovie .
docker run -p 8080:8080 -d bookmymovie

После запуска приложение будет доступно по адресу:

http://localhost:8080/movies