# VollAutomatisierung – SCL-Beispiel: CPU ⇄ Datenbank & OPC UA

Beispielprojekt für **SIMATIC S7-1500** (TIA Portal V16+) in **SCL**.
Es zeigt zwei ergänzende Funktionen:

| FB | Richtung | Aufgabe |
|----|----------|---------|
| `FB_CPU_zu_DB`      | CPU → DB | Liest ausgewählte CPU-Variablen (PEW, Merker, DB-Werte), aktualisiert `DB_Prozessdaten` und sendet die Daten per **TSEND_C** an ein externes Datenbank-Gateway (z. B. SQL/Node-RED). |
| `FB_OPCUA_Client`   | OPC UA ⇄ CPU (invers) | Baut per **OPC_UA_Connect** eine Client-Session zu einem OPC-UA-Server auf, liest bzw. schreibt die gleichen Prozessvariablen über `OPC_UA_ReadList` / `OPC_UA_WriteList`. |

## Dateien

```
DB/
  DB_Prozessdaten.db        Zentraler Datenbank-DB (Datenstruktur)
SCL/
  FB_CPU_zu_DB.scl          CPU-Werte → DB + TCP/IP-Versand
  FB_OPCUA_Client.scl       OPC-UA-Client (inverser Pfad)
  OB1_Main.scl              Zyklischer Aufruf beider FBs
```

## Voraussetzungen

- SIMATIC S7-1500 ab FW **V2.0** (integrierter OPC-UA-Client)
- TIA Portal **V16** oder höher, optimized access aktiviert
- Projektierte TCP-Verbindung „`HW_Connection_DB_Gateway`" für `TSEND_C`
- OPC-UA-Server mit BrowseName-Pfad `Prozess.Temperatur_1` etc. oder
  NamespaceURI `urn:Server:Prozess`

## Import in TIA Portal

1. In TIA Portal → *Programmbausteine* → rechte Maustaste → **Externe Quelle hinzufügen**
2. Die `.scl`-/`.db`-Dateien auswählen
3. **Bausteine aus Quelle erzeugen** → FB/DB werden erzeugt
4. In OB1 die Instanz-DBs automatisch anlegen lassen
5. Verbindungs-ID und IP-Adresse an die Anlage anpassen

## Sicherheitshinweis

Für produktive SQL-Anbindung wird empfohlen, die Datenbank **nicht direkt**
aus der SPS zu öffnen, sondern ein geprüftes Gateway (z. B. OPC UA → SQL,
Node-RED, Industrial Datahub) einzusetzen.
