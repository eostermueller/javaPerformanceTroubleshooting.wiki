# Issue #1
**PROBLEM:**

startWar.sh produces this error message at startup:

    Caused by: org.h2.jdbc.JdbcSQLException: A file path that is implicitly relative to the current working directory 
    is not allowed in the database URL "jdbc:h2:tcp://localhost/perfSandboxDb;SCHEMA=S01". 
    Use an absolute path, ~/name, ./name, or the baseDir setting instead. [90011-191]

**SOLUTION:** 'cd' to the PG_HOME/db folder first before executing startDb.sh.