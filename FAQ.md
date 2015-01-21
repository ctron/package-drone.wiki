# Why Java 8?

Package Drone is partly written in Java 8 and it does use Java 8 features and APIs. Why? Well because this was some motivation to create this project, to try out Java 8 in a more productive scenario. Because it is cool and we can ;-)

# Why not Postgres?

Postgres has an odd way to handle BLOBs. With JDBC you have a Blob type, which can used to stream the content instead of handling a full byte array in-memory. However Postgres has no type to support Blobs in that way. You can either use a byte array only type, or need to use an OID and a list of SQL functions which process the binary content. Since there was a quick alternative to use MySQL, we did that.

# Why not database ABC?

Adding a new database to the setup costs time. Time is money. Money is rare.

Currently we are using Package Drone with Maria DB, so that works for us. If you want a different database you can contribute :smile: I any possible way.