# Architecture

> [Project README](README.md) · [Constraints and tradeoffs](CONSTRAINTS.md)

## Repository layout

```text
src/
├── main/
│   ├── java/com/indicium/
│   │   ├── Main.java                 # Standalone SHA-256 sample
│   │   ├── controllers/              # Case, evidence, timeline, and report logic
│   │   ├── models/                   # Domain and view data models
│   │   ├── repository/               # JDBC repositories and connection pool
│   │   ├── services/                 # Session, access, audit, hashing, storage
│   │   ├── ui/                       # JavaFX application and UI controllers
│   │   └── module-info.java
│   └── resources/com/indicium/ui/
│       ├── *.fxml                    # JavaFX view definitions
│       ├── *.css                     # View styles
│       └── Assets/
database_scripts/
└── setup.sql                         # Checked-in database setup script
docs/                                 # Additional project documents
screenshots/                          # UI screenshots
```

The build is configured in `pom.xml`. It sets Java compiler source/target to
25, declares JavaFX Controls and FXML 21.0.2, PostgreSQL JDBC 42.7.3,
HikariCP 5.1.0, and iText 5.5.13.3. The Maven JavaFX plugin launches
`com.indicium.ui.InvestigationDashBoard`.

## JavaFX flow

`InvestigationDashBoard` is the JavaFX application entry point. Its `start`
method loads `Login.fxml`. `LoginController` validates the entered credentials
through `UserDirectory`, sets the authenticated user in `SessionManager`, and
routes successful logins to the dashboard. The dashboard is composed from
JavaFX UI controllers and FXML views; controller handlers call domain
controllers, services, and repositories as needed.

The code is organized in an MVC-like style: FXML resources define views, UI
classes handle JavaFX interaction, and models/repositories hold domain and
persistence responsibilities. The `controllers` package also contains
workflow logic (for example `CaseManager` and `EvidenceManager`), so the
separation is by convention rather than a strict one-controller-per-view
structure.

## Database layer

Repository classes obtain JDBC connections from
`repository/DatabaseConnectionPool`, which initializes a HikariCP data source
using `database.properties` in the process working directory. It expects
`db.url`; `db.user` and `db.password` are optional properties. No such
configuration file is tracked.

The build includes PostgreSQL's JDBC driver, but the checked-in
`database_scripts/setup.sql` uses MySQL syntax (`USE`, `AUTO_INCREMENT`, and
`INSERT IGNORE`). As a result, the runtime database cannot be identified
reliably from the repository alone, and the checked-in setup script should not
be assumed compatible with the declared PostgreSQL driver. See
[Constraints and tradeoffs](CONSTRAINTS.md#2-database-configuration-and-dialect-mismatch).

## Related documentation

- [Constraints and tradeoffs](CONSTRAINTS.md)
