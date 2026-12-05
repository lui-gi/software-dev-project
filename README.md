# repository for CSC 3350's group project


## layout

```
BUILD.md       # how to build the DB, compile, run and test
PROJECT.md     # the instructions for the project

sql/           # schema scripts, run in numeric order (01 drops and recreates employeeData)
lib/           # MySQL JDBC driver (mysql-connector-j 9.7.0)

src/
  EmployeeManagementSystem.java  # entry point, starts ems.ui.ConsoleApp
  ems/
    ui/        # console menus and prompts (HR Admin menu, employee menu, forms)
    service/   # business rules: login (PBKDF2), role checks, validation, raises, reports
    db/        # DAOs (data access classes): all SQL lives here, parameterized JDBC queries
    model/     # plain data classes (Employee, Address, User, PayStatement, ...)
    error/     # custom exceptions (validation, access denied, data access)
    tools/     # SeedUsers: creates the demo logins

test/
  ems/         # TestRunner: pass/fail cases T1-1 to T10-4 (rebuilds the DB before each test)

docs/          # ignore this, it's gitignored and only for our invidiual submission files
```


