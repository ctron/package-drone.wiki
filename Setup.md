In short you have to:
* Install Java 8
* Install MariaDB/MySQL
 * Create a new database
 * Create a new user and grant all access to the database
 * Execute `create.sql` as this new user
* Unzip `package-drone-server.zip`
* Run `java -jar plugins/org.eclipse.equinox.launcher_*.jar`
* Direct your browser to <http://localhost:8080/server>
* Dance the [skeleton dance](https://www.youtube.com/watch?v=wbTTyacCO5c)