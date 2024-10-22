## Scripte 

Dieser Markdown-Code sorgt dafür, dass der Text über und unter dem Script normal angezeigt wird, während der Code in einem grau hinterlegten Block erscheint. Es müssen am Anfang ```irgendetwas hinterlegt sein und am Ende ``` 

---

```python
# config.py

# Pfad zur DuckDB-Datenbankdatei
DUCKDB_PATH = 'C:/data/tankerkoenig01/my_duckdb_instance.duckdb'

# Weitere Optionen oder Einstellungen für die DuckDB-Instanz (optional)
DUCKDB_SETTINGS = {
    'enable_http': True,  # Beispiel für eine mögliche Einstellung
    'cache_size': 1024    # Beispiel für den Cache in MB
}
RAW_FOLDER = "raw"   
WORK_FOLDER = "work"
ARCHIVE_FOLDER = "archiv"


```
_ 1. Datenimport in DuckDB (CSV zu Parquet konvertieren)_

```python

import duckdb

# Verbindung zur DuckDB-Datenbank herstellen
con = duckdb.connect('C:/data/tankerkoenig01/my_duckdb_instance.duckdb')

# CSV-Datei laden und in eine Parquet-Datei konvertieren
con.execute("""
    COPY (SELECT * FROM 'C:/data/tankerkoenig01/fuel_prices.csv') 
    TO 'C:/data/tankerkoenig01/fuel_prices.parquet' 
    (FORMAT PARQUET);
""")

```

_2. Datenabfrage (Beispiel für Preisänderungen)_

```sql

-- Abfrage der letzten 10 Preisänderungen
SELECT date, station_uuid, diesel, e5, e10
FROM 'C:/data/tankerkoenig01/fuel_prices.parquet'
ORDER BY date DESC
LIMIT 10;

```
---


## Programmierframeworks & Sprachen 


---

## Datenbank Engine 

----

## Datenformate 

----
