# Using MySQL

The P3J has been tested to work well with MySQL, even if relatively large population projections are conducted. We therefore recommend to configure the P3J to use MySQL, instead of using the default setup that relies on [HyperSQL](http://hsqldb.org).

Do the following steps to use the P3J with MySQL:

1.  Download and install the latest stable [MySQL server](http://mysql.com).
2.  Create a data base schema for the P3J, e.g. `pppm_db`.
3.  Start the P3J and go to `File / Preferences ...`
4.  Select MySQL for your database connection
5.  Enter the URL of the database, your user name, and your password. **Note: the password is currently stored in clear text, so make sure that you use an account with no other privileges than accessing the database scheme of the P3J!**

## Using alternative DBMS

You can use the P3J with other DBMS as well, as long as they are supported by the [Hibernate](http://hibernate.org ) version that is used (i.e. a dialect is available for it) and a corresponding [JDBC](http://www.oracle.com/technetwork/java/javase/jdbc) driver can be found on the class path (so you probably have to drop a `*.jar` file that contains it into the  `libs` directory). Apart from this, simply follow the above steps for configuring the P3J to work with MySQL, but select the `Generic` database connection in `File / Preferences ...`.