# Employee Management System (CSC 3350 group project)

A Java console application for company Z's HR department. It replaces an HR admin editing the `employeeData` MySQL database by hand with DBeaver and the root account. Instead there are role-based logins: the **HR Admin** gets full create, read, update and delete access, and **General Employees** can see only their own personal data and pay history.

## Quick start

Full instructions, including how to create the limited database account, are in [BUILD.md](BUILD.md).

```bash
cat sql/*.sql | mysql -u root -p                  # 1. build the database 
mkdir -p out
javac -d out -cp "lib/*" $(find src -name '*.java')   # 2. compile
java -cp "out:lib/*" ems.tools.SeedUsers          # 3. create the demo logins (once)
java -cp "out:lib/*" EmployeeManagementSystem     # 4. run
```


### Environment variables

Connection settings come from the environment, so no password is stored in the source.

| Variable | Used by | Default |
|---|---|---|
| `EMS_DB_URL` | app, SeedUsers | `jdbc:mysql://localhost:3306/employeeData` |
| `EMS_DB_USER` / `EMS_DB_PASS` | app, SeedUsers, tests | tests fall back to `root` / empty |
| `EMS_SEED_PASSWORD` | SeedUsers | none (required, 8+ characters) |
| `EMS_TEST_ADMIN_URL` | TestRunner | `jdbc:mysql://localhost:3306/` |

To use FreeSQLDatabase.com instead of a local server, point `EMS_DB_URL` at it.

### Demo logins

Created by `SeedUsers`. All four accounts use the password set in `EMS_SEED_PASSWORD`.

| Username | Role | Linked employee |
|---|---|---|
| `hradmin` | HR Admin | none |
| `employee1` | General Employee | empID 1 |
| `employee2` | General Employee | empID 2 |
| `employee3` | General Employee | empID 3 |

The program exits after 3 failed login attempts.

## Features and requirements

How each user-story feature maps to the code and its test cases:

| Feature | Role | Where | Tests |
|---|---|---|---|
| Secure login with role-based access | both | `AuthService`, `Access` | T4-1 to T4-6 |
| Search by empID, name, DOB or SSN, then edit | HR Admin | `HrMenu`, `SearchPrompt`, `EmployeeService` | T5-1 to T5-8, T1-1 to T1-8 |
| Search for viewing (own record only) | Employee | `EmployeeMenu` | T5-7 |
| Delete by empID, with confirmation | HR Admin | `HrMenu`, `EmployeeService` | T2-1 to T2-6 |
| Raise salaries by % below a given amount | HR Admin | `SalaryService.raiseBelow` | T3-1 to T3-6 |
| Raise salaries by % within a range (limits inclusive) | HR Admin | `SalaryService.raiseBetween` | S-1 to S-3 |
| Pay statement history, most recent first | Employee | `ReportService` | T6-1, T6-2 |
| Total pay for a month by job title | HR Admin | `ReportService` | T7-1 to T7-3 |
| Total pay for a month by division | HR Admin | `ReportService` | T8-1, T8-2 |
| New hires within a date range | HR Admin | `ReportService` | T9-1 to T9-3 |
| Add a new employee (empID is generated automatically) | HR Admin | `HrMenu`, `EmployeeForm`, `EmployeeService` | T10-1 to T10-4 |

Design decisions where the spec leaves room for interpretation:

- **New hires report:** HR Admin only. The spec does not name a role for it.
- **Employee search:** a General Employee can search only their own record, so search never reveals other employees' data.

## Security

- Login passwords are stored only as a PBKDF2 hash (HMAC-SHA256, 120,000 iterations) with a random salt, never in plain text (T4-6).
- The app connects with a limited `ems_app` MySQL account (SELECT, INSERT, UPDATE, DELETE on `employeeData`), never as root.
- All SQL is parameterized (T5-8 tests an injection attempt).
- Role checks run in the service layer (`Access.requireHr`), so they apply no matter which menu calls the service.
- The program exits after 3 failed login attempts (T4-5).

## Database

The schema is in third normal form. Run the scripts in `sql/` in numeric order:

| Script | What it does |
|---|---|
| `01_schema.sql` | Drops and recreates `employeeData`; base tables (`employees`, `division`, `job_titles`, `employee_division`, `employee_job_titles`, `payroll`) |
| `02_foreign_keys.sql` | Required primary/foreign keys from `employee_division`, `employee_job_titles` and `payroll` to `employees`, `division` and `job_titles` |
| `03_normalization.sql` | `states`, `cities` and `addresses` tables; `addresses.empID` and `employees.addressID` foreign keys; demographic columns (DOB, phone, emergency contact) |
| `04_seed_states.sql` | All 50 US state abbreviations |
| `05_indexes.sql` | Indexes on the search fields (name, DOB, unique SSN) and report columns (hire date, payroll by employee and date) |
| `06_users.sql` | `users` table for logins (hash and salt only) |
| `99_sample_data.sql` | Optional sample data: 3 employees, two of them roommates sharing one address |

Addresses are shared through `employees.addressID`, so roommates don't duplicate an address row. The indexes are there to keep searches and reports fast as the company grows from about 100 to about 300 employees.

## Layout

The code is split into layers. Calls go one way, `ui` → `service` → `db`, and `model` and `error` are shared by all three. All SQL is in `db/`, all business rules and role checks are in `service/`, and all input and output is in `ui/`.

```
BUILD.md       # how to build the DB, compile, run and test
PROJECT.md     # the instructions for the project

sql/           # schema scripts, run in numeric order (01 drops and recreates employeeData)
lib/           # MySQL JDBC driver (mysql-connector-j 9.7.0)

src/
  EmployeeManagementSystem.java  # entry point, starts ems.ui.ConsoleApp
  ConnectionFactory.java         # empty placeholder, not used (connections are made in ems.db.Database)
  ems/
    ui/        # console menus and prompts (HR Admin menu, employee menu, forms)
    service/   # business rules: login (PBKDF2), role checks, validation, raises, reports
    db/        # DAOs (data access classes): all SQL lives here, parameterized JDBC queries
    model/     # plain data classes (Employee, Address, User, PayStatement, ...)
    error/     # custom exceptions (validation, access denied, data access)
    tools/     # SeedUsers: creates the demo logins

test/
  ems/
    TestRunner.java  # pass/fail cases T1-1 to T10-4 plus S-1 to S-3 (rebuilds the DB before each test)
    ui/UiScripts.java  # drives the console menus with scripted input for UI tests

out/, out-test/  # compiled classes (gitignored)
docs/            # gitignored, only for our individual submission files
```

## Testing

> btw: the tests drop and rebuild `employeeData` from `sql/` before every test so run them only against a throwaway server and not against real data, also the test account must be allowed to drop and create databases.

```bash
export EMS_TEST_ADMIN_URL='jdbc:mysql://localhost:3306/'
mkdir -p out-test
javac -d out-test -cp "out:lib/*" $(find test -name '*.java')
java -cp "out-test:out:lib/*" ems.TestRunner sql
```

Each line prints `PASS` or `FAIL` with its test ID. T1-1 to T10-4 match the programming tasks in our design document. S-1 to S-3 are extra tests for the salary-range raise.
