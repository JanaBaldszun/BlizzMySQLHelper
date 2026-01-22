
# BlizzMySQLHelper

PowerShell module for reliably importing PowerShell objects into existing MySQL tables with automatic **INSERT or UPDATE (Upsert)** logic and optional **script execution tracking**.

This module is intentionally minimal. It does exactly two things — and does them correctly.

---

## 📦 What This Module Does

BlizzMySQLHelper provides exactly two commands:

| Command                | Description                                               |
| ---------------------- | --------------------------------------------------------- |
| **Import-BlizzObject** | Inserts or updates a PowerShell object into a MySQL table |
| **Set-UpdatesDate**    | Stores the last execution time of a script in MySQL       |

The module assumes:

* Tables already exist
* Primary keys are defined
* Column names match object property names

---

## 🚧 Requirements

* PowerShell **7+**
* **MySQL Server**
* PowerShell module **SimplySql**

Install required modules:

```powershell
Install-Module SimplySql
Install-Module BlizzMySQLHelper
```

---

## 🔌 Connecting to MySQL

BlizzMySQLHelper uses SimplySql for database connections.

```powershell
Open-MySqlConnection -Server localhost -Database wow -Username root -Password pass -ConnectionName MyDB
```

---

## Import-BlizzObject

Writes a PowerShell object into an existing MySQL table using:

```sql
INSERT ... ON DUPLICATE KEY UPDATE
```

This means:

* If the primary key does not exist → **INSERT**
* If the primary key exists → **UPDATE**

No duplicates. No manual checks.

---

### Syntax

```powershell
Import-BlizzObject -Table <string> -Object <psobject> -ConnectionName <string>
```

### Parameters

| Parameter        | Description                                |
| ---------------- | ------------------------------------------ |
| `Table`          | Target MySQL table name                    |
| `Object`         | PowerShell object containing column values |
| `ConnectionName` | Name of the active SimplySql connection    |

---

### Example

MySQL table:

```sql
CREATE TABLE characters (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    level INT,
    class VARCHAR(30)
);
```

PowerShell:

```powershell
$Character = [PSCustomObject]@{
    id    = 1001
    name  = "Strandmaus"
    level = 70
    class = "Hunter"
}

Import-BlizzObject -Table "characters" -Object $Character -ConnectionName "MyDB"
```

Result:

* If `id = 1001` does not exist → row is inserted
* If `id = 1001` exists → row is updated

---

## Set-UpdatesDate

Stores the timestamp of the last successful script execution in MySQL.

Designed for:

* Scheduled tasks
* Cron jobs
* Data pipelines

---

### Required Table

```sql
CREATE TABLE updates (
    filename VARCHAR(255) PRIMARY KEY,
    lastupdate DATETIME
);
```

---

### Syntax

```powershell
Set-UpdatesDate -ConnectionName <string> -Filename <string>
```

---

### Example

```powershell
Set-UpdatesDate -ConnectionName "MyDB" -Filename "Import-Characters.ps1"
```

MySQL result:

| filename              | lastupdate          |
| --------------------- | ------------------- |
| Import-Characters.ps1 | 2026-01-22 18:44:12 |

---

## Typical Workflow

```powershell
Open-MySqlConnection -Server localhost -Database wow -Username root -Password pass -ConnectionName MyDB

Import-BlizzObject -Table "characters" -Object $Character -ConnectionName MyDB
Import-BlizzObject -Table "mounts"     -Object $Mount     -ConnectionName MyDB

Set-UpdatesDate -ConnectionName MyDB -Filename $MyInvocation.MyCommand.Name

Close-SqlConnection -ConnectionName MyDB
```

---

## Design Rules

BlizzMySQLHelper:

* does **not** create tables
* does **not** modify schemas
* does **not** validate structure

It only does one thing:

> PowerShell Object → MySQL Row

Everything else belongs to your database design.

---

## 🔄 Updates and Maintenance

World of Warcraft is continuously evolving. Although I strive to keep these modules updated, please note there may be occasional delays due to private maintenance. Feel free to open an issue or contact me through GitHub.

---

## 🔗 Where to Find the Modules

Modules are available at my [PowerShell Gallery Profile](https://www.powershellgallery.com/profiles/JanaBaldszun).

---

## 💬 Feedback

I appreciate your feedback! Share your thoughts, suggestions, or usage examples!

---

## ⚖️ License

This project is licensed under the **MIT License**.

---