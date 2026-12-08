<div align="center">

<img src="src/main/resources/com/indicium/ui/Assets/Indicium_Logo.png" alt="Indicium Logo" width="300" />

# INDICIUM
### Forensic Case Management System

![Java](https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21.0.2-0097A7?style=for-the-badge&logo=java&logoColor=white)
![Database](https://img.shields.io/badge/JDBC-PostgreSQL%20driver-3ECF8E?style=for-the-badge&logo=postgresql&logoColor=white)
![HikariCP](https://img.shields.io/badge/HikariCP-Pooling-FF6F00?style=for-the-badge&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-7B1FA2?style=for-the-badge)
![Contributors](https://img.shields.io/badge/Contributors-3-0097A7?style=for-the-badge&logo=github&logoColor=white)

*A desktop application for managing forensic investigations,*
*evidence tracking, chain-of-custody workflows, and administration.*

[Features](#-features) · [Screenshots](#-screenshots) · [Build and Run](#-build-and-run) · [Docs](#-documentation) · [Contributors](#-contributors)

</div>

---

## 📌 Overview

**Indicium** is a JavaFX desktop application for forensic case management. It includes case and evidence workflows, timeline tracking, integrity verification, audit logging, and administrative controls.

The build sets Java source/target compatibility to 25 and declares JavaFX 21.0.2 and PostgreSQL JDBC 42.7.3. Database configuration is read from `database.properties`. The checked-in setup SQL uses MySQL syntax, so the script and declared driver need to be aligned before database setup.

GitHub lists three repository contributors. The available local history does not establish course, schedule, or database-selection history.

---

## ✨ Features

The source includes modules for cases, evidence, timelines, correlation links,
notes and tasks, reports, identity management, and audit logging. `HashGenerator`
provides SHA-256 file hashing; login uses SHA-256 password hashing. The
application also includes admin/investigator roles and system-lockdown code.
See [Architecture](ARCHITECTURE.md) for the application flow and
[Constraints](CONSTRAINTS.md) for security and deployment caveats.

---

## 🖥️ Screenshots


| Home Dashboard | Case Manager |
|:-:|:-:|
| ![Home](screenshots/Home.png) | ![Cases](screenshots/Cases.png) |

| Evidence Module | Integrity Manager |
|:-:|:-:|
| ![Evidence](screenshots/Evidence.png) | ![Integrity](screenshots/Integrity.png) |

---

## ⚡ Build and Run

```bash
git clone https://github.com/Hashimk101/indicium.git
cd indicium
# Configure database.properties in the project working directory.
# It must define db.url and may define db.user and db.password.
mvn clean javafx:run
```

The Maven JavaFX plugin starts `com.indicium.ui.InvestigationDashBoard`. A compatible database and schema must be configured separately; see [Architecture](ARCHITECTURE.md) and [Constraints](CONSTRAINTS.md) for the current driver/schema mismatch.

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [📐 Architecture](ARCHITECTURE.md) | Actual source layout, JavaFX flow, and database layer |
| [⚖️ Constraints](CONSTRAINTS.md) | Verified implementation constraints and known tradeoffs |

---

## 🛠️ Built With

- **[Java 25](https://openjdk.org/)** — Maven compiler source/target
- **[JavaFX 21.0.2](https://openjfx.io/)** — Desktop UI framework
- **[PostgreSQL JDBC Driver 42.7.3](https://jdbc.postgresql.org/)** — Declared JDBC driver
- **[HikariCP](https://github.com/brettwooldridge/HikariCP)** — High-performance connection pooling
- **[iText 5.5.13.3](https://itextpdf.com/)** — PDF generation dependency
- **[Maven](https://maven.apache.org/)** — Build and dependency management

---

## 👥 Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Hashimk101">
        <img src="https://github.com/Hashimk101.png" width="80" style="border-radius:50%" /><br/>
        <b>Hashim Khushal Khan</b>
      </a><br/>
      <a href="https://github.com/Hashimk101">@Hashimk101</a>
    </td>
    <td align="center">
      <a href="https://github.com/Hadiah-Batool">
        <img src="https://github.com/Hadiah-Batool.png" width="80" style="border-radius:50%" /><br/>
        <b>Hadiah Batool</b>
      </a><br/>
      <a href="https://github.com/Hadiah-Batool">@Hadiah-Batool</a>
    </td>
    <td align="center">
      <a href="https://github.com/bilalxfaisal">
        <img src="https://github.com/bilalxfaisal.png" width="80" style="border-radius:50%" /><br/>
        <b>Muhammad Bilal Faisal</b>
      </a><br/>
      <a href="https://github.com/bilalxfaisal">@bilalxfaisal</a>
    </td>
  </tr>
</table>

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

*Built as a collaborative project demonstrating Java desktop development,*
*forensic data management, and administrative workflows.*

⭐ **Star this repo if you found it useful!**

</div>
