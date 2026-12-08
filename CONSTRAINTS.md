# Constraints and Tradeoffs

This document records constraints visible in the repository. It distinguishes
verified implementation facts from project history or intent that the checked-in
code cannot establish.

## 1. Java desktop application

**Evidence:** `pom.xml` sets the Java compiler source and target to 25 and
declares JavaFX Controls and FXML 21.0.2. The Maven JavaFX plugin starts
`com.indicium.ui.InvestigationDashBoard`, which opens the login screen. FXML,
CSS, and JavaFX UI code are stored under `src/main/resources` and
`src/main/java/com/indicium/ui`.

**Tradeoff:** The application is built around a desktop JavaFX interface;
browser and mobile clients are not part of this repository. This avoids
requiring a web UI for the implemented workflow, but limits access to the
desktop application.

**Not established by the repository:** A course mandate, course name, semester,
project duration, or reasons for choosing this stack.

## 2. Database configuration and dialect mismatch

**Evidence:** The build declares PostgreSQL JDBC 42.7.3 and HikariCP 5.1.0.
`DatabaseConnectionPool` loads `database.properties` from the process working
directory, reads `db.url`, and optionally reads `db.user` and `db.password`.
Repository classes use JDBC through this pool. No `database.properties` file,
database file, SQLite/H2 JDBC dependency, or Docker Compose file is tracked.

However, `database_scripts/setup.sql` uses MySQL-specific syntax, including
`USE`, `AUTO_INCREMENT`, and `INSERT IGNORE`. The checked-in setup script
therefore does not match the PostgreSQL driver declaration. The repository
does not establish which database configuration was used at runtime; do not
assume that it uses SQLite or that the checked-in schema runs unchanged on
PostgreSQL.

**Tradeoff:** JDBC repositories and an external properties file allow the
connection endpoint and credentials to be supplied outside the source code.
The deployment is not self-contained: it needs a compatible database,
configuration, and schema. The dialect mismatch must be resolved before a
reproducible database setup can be documented.

## 3. Password hashing and the standalone `Main` class

**Evidence:** Login and password-management paths call
`SessionManager.hashSHA256`, which computes a plain SHA-256 digest. The code
does not add a salt or use a password-specific hashing algorithm. Separately,
`src/main/java/com/indicium/Main.java` contains the literal `ADMIN1234` and
prints that string and its SHA-256 digest. The Maven JavaFX plugin does not
launch this class; it launches `InvestigationDashBoard`.

**Tradeoff:** SHA-256 is available through the JDK and is also used by the
application's file-integrity functionality, but a fast, unsalted digest is
not appropriate password storage for production. The sample string in
`Main.java` is not evidence of an application login credential.

**Production consideration:** Replace password hashing with a salted,
password-specific algorithm and remove or clearly isolate the standalone
sample before deployment. Review database credentials and access controls
alongside that change.

## 4. Code size, tests, and project history

**Evidence:** `EvidenceDashBoardController.java` is 1,088 lines in the current
checkout. No test source files or test suite are present in the tracked tree.
GitHub lists three repository contributors, but the local Git history is
grafted and contains only one visible commit; it cannot establish a deadline,
work schedule, or reason for code structure.

**Tradeoff:** The large dashboard controller and absence of checked-in tests
make behavior harder to isolate and regression-test. These are observable
maintenance constraints, not evidence of why the code was written this way.

## Claims intentionally not made

The repository does not verify a course grade, a three-person course team,
original PostgreSQL-to-SQLite migration, offline/single-JAR deployment,
production or law-enforcement readiness, or a particular rationale for
choosing the database. Those claims are not treated as project constraints
without evidence.
