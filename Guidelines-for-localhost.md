1. Clone this repository
2. Open project -> application.properties -> change your data:
![image](https://user-images.githubusercontent.com/74858032/178805936-2624afc2-e06e-4ddd-8d87-2a7ddf96f52a.png)

* a. spring.datasource.url=jdbc:mysql://localhost:3306/yourDatabaseName
* b. Turn on your database server (I using XAMPP)
* c. Open your browser, go to localhost/phpmyadmin -> SQL
* d. 'CREATE DATABASE yourDatabaseName'
* e. Back to the project, uncomment autocreate rows and start the project.
![image](https://user-images.githubusercontent.com/74858032/178805662-007ad37f-5264-4bb6-94a8-1dc819a4fb87.png)

(In the terminal you can get an exception saying you couldn't create a 'course reviews' table.
Restarting project should fix this issue.(PostgreSQL))
3. Go to localhost/phpmyadmin -> yourDatabaseName -> SQL
4. Open MySQL.txt, insert all rows which contains INSERT..
5. Go to localhost:8080 in your browser
6. After these steps you can test the application.
