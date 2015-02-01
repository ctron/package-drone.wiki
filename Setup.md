# Install MariaDB/MySQL

Internally JPA using Eclipse Link and Gemini JPA is used. This requires the use of the OSGi DataSourceFactory specification, which is provided by Gemini DBAccess and easily allows the use of MySQL using its JDBC connector.

However the actual server for testing and running Package Drone is in our primary use case MariaDB. This works, since right now the MySQL JDBC driver still can access the version of Maria DB which is distributed by Ubuntu 14.04. True, this is our specific setup and we don't want to add any specifics to Maria DB, since neither Eclipse Link nor Gemini DBAccess are aware of Maria DB right now.

So as long as you go with MySQL, everything should be fine.

## Create a new database

```
$ mysqladmin create pd
```

## Create a new user

Log on, as an administrator, to you MySQL database using the command line tool `mysql` and execute the following commands:

```
CREATE USER 'pd'@'localhost' IDENTIFIED BY 'pdpass';
GRANT ALL ON pd.* TO 'pd'@'localhost';
```

Or when using Docker (with the default bridge on 172.17.0.0):

```
CREATE USER 'pd'@'172.17.0.0/255.255.0.0' IDENTIFIED BY 'pdpass';
GRANT ALL ON pd.* TO 'pd'@'172.17.0.0/255.255.0.0';
```

*Note:* When you are using docker or a database instance on a remote host, you might need to set 'bind-address = 0.0.0.0` in the file `/etc/mysql/my.cnf` and *restart* mysql.

*Note:* In most cases you start the `mysql` command line tool with `mysql -u root -p`

# Login in as "admin"

**Note**: Before version 0.0.8, this step was not necessary since there was no authentication system.

Direct your browser to <http://localhost:8080/>. Unless the database connection is already configured, this will always redirect to you the setup page. It will explain you in short detail what has to be done in order to setup up your package drone instance. The following sections describe it in more detail.

The first step is to log in as "admin". Since there is currently no database configured, also the user service is not able to work and authenticate you.

In order to not just open the application to any user hitting the URL, package drone has a default user called "admin" (the name can be changed and the user be disabled later), which has full administration 
privileges.

The password of the admin user is created when the system starts up. It is printed out on the console and written to a file in the file system. Name of the file is `~/.drone-admin-token`. When you install Package Drone using the .deb or .rpm packages, the username is `pdrone`. So the file will be `~pdrone/.drone-admin-token` if you want to access the token being a different user.

**Note**: The character `~` represents the "home directory" of a user in Unix/Linux.

# Configure the database connection

Select the JDBC driver you which to use (at the moment this is only MySQL, unless you added a different OSGi capable JDBC driver).

Enter the database URI, username and password and save the information. For this example the database URI would be `jdbc:mysql://localhost/pd`.

Once the correct information was saved, the navigation menu will show additional menu entry and will no longer redirect you to the setup page.

# Create or upgrade the database structure

If you need to create of upgrade the database structure you will get an button for that on the right side, after successfully entering the database credentials. Press the button "Install" or "Upgrade" to perform this task.

**Note**: Before doing things like this, it is best to have a backup of your data ready!

**Note**: If you need to create the database schema manually,e xecute the file [create.sql](https://github.com/ctron/package-drone/blob/master/de.dentrassi.pm.database/sql/create.sql) using the `mysql` command line tool.

# Setting up the mail service

Since version 0.0.8, Package Drone can send out e-mails. In order to trigger a password reset, or verify the e-mail of a user who is registering with package drone.

In order to do this, package drone needs an SMTP server which actually delivers those e-mails. This can be any SMTP server, either local or remote. However the mail server must allow you to relay messages, not all SMPT server configurations allow this.

After setting up the database link, go to "Administration" -> "Mail" and enter your SMTP connectivity information (host, username, password, etc...). When the service is configured, you can also try and send a test mail.

# Creating channels

See [Using](https://github.com/ctron/package-drone/wiki/Using).