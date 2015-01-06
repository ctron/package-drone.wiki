# Short version

You have to:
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

# Longer version

*Note*: This instruction assumes that you are working on a Unix/Linux based environment. Command prefixed with "$" later on indicate that this command should be run from the shell. The "$" character is not to be typed as command itself.

## Java 8

Package Drone is partly written in Java 8 and it does use Java 8 features and APIs. Why? Well because this was some motivation to create this project, to try out Java 8 in a more productive scenario. Because it is cool and we can ;-)

## Install MariaDB/MySQL

Internally JPA using Eclipse Link and Gemini JPA is used. This requires the use of the OSGi DataSourceFactory specification, which is provided by Gemini DBAccess and easily allows the use of MySQL using its JDBC connector.

However the actual server for testing and running Package Drone is in our primary use case MariaDB. This works, since right now the MySQL JDBC driver still can access the version of Maria DB which is distributed by Ubuntu 14.04. True, this is our specific setup and we don't want to add any specifics to Maria DB, since neither Eclipse Link nor Gemini DBAccess are aware of Maria DB right now.

So as long as you go with MySQL, everything should be fine.

### Why not Postgres? Why not ABC?

Postgres has an odd way to handle BLOBs. With JDBC you have a Blob type, which can used to stream the content instead of handling a full byte array in-memory. However Postgres has no type to support Blobs in that way. You can either use a byte array only type, or need to use an OID and a list of SQL functions which process the binary content. Since there was a quick alternative to use MySQL, we did that.

### Create a new database

```
$ mysqladmin create pd
```

### Create a new user

Log on, as an administrator, to you MySQL database using the command line tool `mysql` and execute the following commands:

```
CREATE USER 'pd'@'localhost' IDENTIFIED BY 'pdpass';
GRANT ALL ON pd.* TO 'pd'@'localhost';
```

### Creating the table structure

**Note**: This should be gone in version 0.0.4, when [issue #7](https://github.com/ctron/package-drone/issues/7) is fixed.

Execute the file [create.sql](https://github.com/ctron/package-drone/blob/master/de.dentrassi.pm.database/sql/create.sql) using the `mysql` command line tool.

## Install the server

Download the latest version from the [releases page](https://github.com/ctron/package-drone/releases). Unzip the file at a location where the server binaries should be placed.

## Starting the server

*Note*: At the moment there are no SysV, Upstart, SystemD or other startup scripts.

Change into the directory that was just unzipped and start the server by executing:

```
$ java -jar plugins/org.eclipse.equinox.launcher_*.jar
```

*Note*: If `java` is not located in you local PATH, or the `java` executable on you PATH is not Java 8, then you need to specific the correct location of your `java` executable instead!

*Note*: In order to run the server in the background and still be able to access the OSGi console, you can use the `screen` command.

## Setup up package drone

Direct your browser to <http://localhost:8080/>. Unless the database connection is already configured, this will always redirect to you the setup page. Select the JDBC driver you which to use (at the moment this is only MySQL, unless you added a different OSGi capable JDBC driver).

Enter the database URI, username and password and save the information. For this example the database URI would be `jdbc:mysql://localhost/pd`.

Once the correct information was saved, the navigation menu will show additional menu entry and will no longer redirect you to the setup page.

## Configuring package drone

See [Using](https://github.com/ctron/package-drone/wiki/Using).