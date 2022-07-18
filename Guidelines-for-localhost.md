1. Clone this repository `$ git clone https://github.com/InFM8/TeacherOnlineCourses.git`
2. Open project -> resources/application.properties -> change your data:

*  a. `spring.datasource.url=jdbc:mysql://localhost:3306/yourDatabaseName`
*  b. Turn on your database server (I using [XAMPP](https://www.apachefriends.org/index.html) package)
*  c. Open your browser, go to localhost/phpmyadmin -> SQL
*  d. `CREATE DATABASE yourDatabaseName`
*  e. Back to the project -> resources/application.properties, uncomment 'automatically creating' rows and start the project.
![image](https://user-images.githubusercontent.com/74858032/178805662-007ad37f-5264-4bb6-94a8-1dc819a4fb87.png)

* (In the terminal you can get an exception saying you couldn't create a 'course reviews' table.
Restarting project should fix this issue.(PostgreSQL))
3. Back to browser, go to localhost/phpmyadmin -> yourDatabaseName -> SQL
4. Open project files -> MySQL.txt and insert all rows which contains `INSERT`...
5. Go to localhost:8080 in your browser
6. After these steps you can test the application locally.
