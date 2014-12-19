In short you have to:
* Install Java 8 (yes, 8!)
* Install MariaDB/MySQL
 * Create a new database
 * Create a new user and grant all access to the database
 * Create the database structure by executing [create.sql](https://github.com/ctron/package-drone/blob/master/de.dentrassi.pm.database/sql/create.sql) as this new user
* Unzip `package-drone-server.zip` - download from [here](https://github.com/ctron/package-drone/releases)
* Run `java -jar plugins/org.eclipse.equinox.launcher_*.jar`
* Direct your browser to <http://localhost:8080/> (before version 0.0.3 this was <http://localhost:8080/server>)
* Enter database information
 * URI - For MySQL - `jdbc:mysql://localhost/database-name`
* Dance the [skeleton dance](https://www.youtube.com/watch?v=wbTTyacCO5c)