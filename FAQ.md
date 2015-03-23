# Why Java 8?

Package Drone is partly written in Java 8 and it does use Java 8 features and APIs. Why? Well because this was some motivation to create this project, to try out Java 8 in a more productive scenario. Because it is cool and we can ;-)

# What about Postgres?

Starting with Package Drone 0.5.0 the situation about Postgres has shifted a lot towards Postgres. With the recent driver version 9.4 and help from @cptmauli Package Drone runs a lot better with Postgres than it does with MySQL. So the future versions of Package Drone will favor Postgres over MySQL/MariaDB. Support for MySQL will still continue!

## Before Package Drone 0.5.0

Postgres has an odd way to handle BLOBs. With JDBC you have a Blob type, which can used to stream the content instead of handling a full byte array in-memory. However Postgres has no type to support Blobs in that way. You can either use a byte array only type, or need to use an OID and a list of SQL functions which process the binary content. Since there was a quick alternative to use MySQL, we did that.

# Why not database ABC?

Adding a new database to the setup costs time. Time is money. Money is rare.

Currently we are using Package Drone with MySQL/Maria DB and PostgreSQL, so that works for us. If you want a different database you can still contribute :wink: 