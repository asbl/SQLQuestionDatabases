# SQLQuestionDatabases

External database repository for H5P.SQLQuestion.

The repository exposes a manifest at:

```text
https://raw.githubusercontent.com/asbl/SQLQuestionDatabases/main/manifest.json
```

Each entry points to an SQL file that H5P.SQLQuestion loads into an in-browser
SQLite database with sql.js.

## Manifest format

```json
{
  "version": 1,
  "databases": [
    {
      "id": "world",
      "label": "World (from sqlzoo)",
      "type": "sql_file",
      "url": "databases/world.sql",
      "cleanMySQLDump": false
    }
  ]
}
```

Supported `type` values in H5P.SQLQuestion are:

- `sql_file`: Load an SQL file and import it into a fresh SQLite database.
- `sqlite_file`: Load a SQLite database file directly.
- `inline_sql`: Use SQL embedded directly in the manifest.
