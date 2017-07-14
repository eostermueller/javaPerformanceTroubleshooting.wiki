# Issue #1
**PROBLEM:**

startWar.sh produces this error message at startup:

    Caused by: org.h2.jdbc.JdbcSQLException: A file path that is implicitly relative to the current working directory 
    is not allowed in the database URL "jdbc:h2:tcp://localhost/perfSandboxDb;SCHEMA=S01". 
    Use an absolute path, ~/name, ./name, or the baseDir setting instead. [90011-191]

**SOLUTION:** 'cd' to the PG_HOME/db folder first before executing startDb.sh.


#  Issue #2
If you run into any issues with the install, I suggest you use these instructions to clear out your local maven repository.  As a caution, this will force maven to re-download a great number of files

`mvn -f pom-startWar.xml dependency:purge-local-repository`

The above Maven command [is documented here](mvn -f pom-startWar.xml dependency:purge-local-repository)
Optionally, you might have to replace "pom-startWar.xml" with pom-load.xml.




