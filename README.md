# VollAutomatisierung – SCL: CPU / Datenbank / OPC UA (V2)

Beispielprojekt für **SIMATIC S7-1500** (TIA Portal V17+) in **SCL**.

**V2** nach FAT-Review: alle 16 kritischen Befunde behoben.

| FB | Richtung | Aufgabe |
|----|----------|---------|
| `FB_CPU_zu_DB`    | CPU -> ext. DB   | Liest CPU-Variablen pro Ofen, schreibt in `DB_Prozessdaten`, sendet per **TSEND_C** an ein DB-Gateway. 60-s-Zyklus + ereignisbasiertes Sofort-Senden. Retry bei TCP-Fehler. |
| `FB_OPCUA_Client` | OPC UA <-> CPU   | Baut per **OPC_UA_Connect** eine Session auf, liest/schreibt Prozessvariablen via `OPC_UA_ReadList`/`WriteList`. Auto-Reconnect mit Backoff. Sauberer NodeRelease + Disconnect. |

## Dateien

```
DB/
  UDT_Ofendaten.udt           Datenstruktur pro Ofen (skalierbar)
  UDT_Diagnose.udt            Diagnosestruktur (Fehler, Zaehler, Retry)
  DB_Prozessdaten.db           Array[1..4] of UDT_Ofendaten + Diagnose
SCL/
  FB_CPU_zu_DB.scl             CPU -> DB + TCP/IP (parametrierbar pro Ofen)
  FB_OPCUA_Client.scl          OPC-UA-Client (inverser Pfad, Retry, NodeRelease)
  OB1_Main.scl                 Zyklischer Aufruf (2 Oefen + OPC UA)
  OB100_Startup.scl            Warm-Restart Initialisierung
```

## Voraussetzungen

- SIMATIC S7-1500, FW >= **V2.6** (OPC-UA-Client)
- TIA Portal **V17** oder hoeher, optimized access
- Projektierte TCP-Verbindung (ConnID 16#0001) fuer `TSEND_C`
- OPC-UA-Server mit NamespaceURI `urn:Server:Prozess`

## Import in TIA Portal

1. *Programmbausteine* -> Rechtsklick -> **Externe Quelle hinzufuegen**
2. Zuerst `UDT_*.udt`, dann `DB_*.db`, dann `FB_*.scl`, zuletzt `OB*.scl`
3. **Bausteine aus Quelle erzeugen**
4. Instanz-DBs automatisch anlegen lassen
5. Peripherie-Adressen, IP, NamespaceURI an die Anlage anpassen
