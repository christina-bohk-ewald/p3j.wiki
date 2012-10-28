= Using MySQL =

The P3J has been tested to work well with MySQL, even if relatively large population projections are conducted. We therefore recommend to configure the P3J to use MySQL, instead of using the default setup that relies on [[http://hsqldb.org|HyperSQL]].

Do the following steps to use the P3J with MySQL:

# Download and install the latest stable [[http://mysql.com|MySQL server]].
# Create a data base schema for the P3J, e.g. {{{pppm_db}}}.
# Start the P3J and go to //File / Preferences ...//
# Select MySQL for your database connection
# Enter the URL of the database, your user name, and your password. **Note: the password is currently stored in clear text, so make sure that you use an account with no other privileges than accessing the database scheme of the P3J!**

== Using alternative DBMS ==

You can use the P3J with other DBMS as well, as long as they are supported by the  [[http://hibernate.org|Hibernate]] version that is used (i.e. a dialect is available for it) and a corresponding [[http://www.oracle.com/technetwork/java/javase/jdbc|JDBC]] driver can be found on the class path (so you probably have to drop a {{{jar}}} file that contains it into the {{{libs}}} directory). Apart from this, simply follow the above steps for configuring the P3J to work with MySQL, but select the {{{Generic}}} database connection in //File / Preferences ...//.