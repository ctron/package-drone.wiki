# Install PostgreSQL

Internally, JPA using Eclipse Link, and Gemini JPA is used. This requires the use of the OSGi DataSourceFactory specification, which is included in the newest version of the PostgreSQL JDBC driver.

To learn more how to install PostgreSQL, have a look at the [PostgreSQL wiki](https://wiki.postgresql.org/wiki/Detailed_installation_guides). This guide assumes that PostgreSQL is installed as is on a standard Linux installation.

# PostgreSQL config files

To enable the JDBC driver access to the PostgreSQL server, access via TCP has to be allowed. This can be restricted by user and host (network).

Two files have to be edited to allow it to work.

## postgresql.conf

## pg_hba.conf
