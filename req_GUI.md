### Schnittstellen im Navigationsdisplay

- `Func_Status` (uint8): Statuskodierung

  | Value | Status                 |
  | ----- | ---------------------- |
  | 0     | INACTIVE / OFF         |
  | 1     | STANDBY / HOLD         |
  | 2     | NAV (Routenflug)       |
  | 3     | DIRECT TO (Direktflug) |

- `WP_Active` (uint8, 0–63): Index des aktuell aktiven Wegpunkts.
- `DTG` (Distance To Go, uint16, 0–100 NM in 0,1 NM-Stufen): Distanz zum aktiven Wegpunkt.
- `DTK` (Desired Track, uint16, 0–359° in 1°-Stufen): Soll-Kurs des aktiven Routenabschnitts. (Vorheriger Wegpunkt zu aktiver Wegpunkt)
- `XTK` (Cross Track Error, int16, -50 bis +50 NM in 0,1 NM-Stufen): Querablage zum aktiven Abschnitt

## TODO:

- bei XTK, was bedeutet positives/negatives Vorzeichen (links/rechts)?
- CMD+F TODO suchen!!!
- Was gilt bei Pos_Valid = 0 oder Route_Valid = 0 im laufenden Betrieb?
- Was passiert bei DTG > 100 NM oder XTK außerhalb -50..+50 NM?

---

---

### GUI-001

Im Navigationsdisplay werden folgenden Daten angezeigt:

| Datum         | Typ    | Beschreibung                                                           |
| ------------- | ------ | ---------------------------------------------------------------------- |
| `Func_Status` | uint8  | Statuscode. TODO: auf übersetzungtabelle linken                        |
| `WP_Active`   | uint8  | Index des aktuell aktiven Wegpunkts.                                   |
| `DTG`         | uint16 | (Distance to go) Distanz zum aktiven Wegpunkt.                         |
| `DTK`         | uint16 | (Desired Track) Soll-Kurs vom Vorheriger Wegpunkt zum aktive Wegpunkt. |
| `XTK`         | int16  | Querablage zum aktiven Abschnitt.                                      |

### GUI-002

Das angezeigte Datum `Func_Status` wird stets mit dem aktuellen Systemzustand (0-3) beschrieben. Es gibt keine Sonderfälle.

### GUI-003

Das angezeigte Datum `WP_Active` zeigt den aktiven (aktuell angeflogenen) Wegpunkt an.

### GUI-004

Das angezeigte Datum `DTG` wird mit der Distanz vom eigenen Flugzeug zum aktiven Wegpunkt beschrieben. Der Wertebreich liegt zwischen 0 und 100 NM und ist in 0,1 NM Stufen gespeichert.

### GUI-005

Das angezeigte Datum `DTK` wird mit dem Soll-Kurs vom vorherigen Wegpunkt zum aktiven Wegpunkt beschrieben. Der Wertebreich liegt zwischen 0 und 359° in 1° Stufen.

Gibt es keinen vorherigen Wegpunkt (z.B. bei Anflug des ersten Wegpunktes oder bei DIRECT TO), wird der Soll-Kurs der aktuellen Position des eigenen Flugzeuges zum aktiven Wegpunkt verwendet.

### GUI-006

Das angezeigte Datum `XTK` zeigt die Querablage zum aktiven Abschnitt an. Der Wertebreich liegt zwischen -50 NM und +50 NM in 0,1 NM Stufen.

Gibt es keinen aktiven Abschnitt (z.B. bei Anflug des ersten Wegpunktes oder bei DIRECT TO), wird dieses Feld auf dem Navigationsdisplay mit `-` beschrieben.

### GUI-010

Solange das System aus (`Func_Status = 0`) oder auf Standby (`Func_Status = 1`) ist, wird `WP_Active`, `DTG`, `DTK` und `XTK` auf dem Navigationsdisplay mit einem einfachen `-` beschrieben.
