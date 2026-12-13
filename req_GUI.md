### Referenz: Statuskodierung (Func_Status)

| Wert (`uint8`) | Zustand | Bedeutung |
| --- | --- | --- |
| 0 | INACTIVE / OFF | Autopilot ist inaktiv (`AP_Active = 0`). |
| 1 | STANDBY / HOLD | Autopilot ist aktiv (`AP_Active = 1`), jedoch ohne aktive Wegpunkt- oder Routenführung. |
| 2 | NAV | Autopilot ist aktiv (`AP_Active = 1`) und folgt der gespeicherten Route. |
| 3 | DIRECT TO | Autopilot ist aktiv (`AP_Active = 1`) und führt direkt zum ausgewählten Wegpunkt. |

---

### GUI-001 Schnittstelle zum Navigationsdisplay

Das Funktions-Steuergerät stellt dem Navigationsdisplay die Signale `Func_Status`, `WP_Active`, `DTG`, `DTK` und `XTK` gemäß folgender Spezifikation zur Anzeige bereit:

| Signal | Typ | Einheit / Auflösung | Wertebereich | Beschreibung |
| --- | --- | --- | --- | --- |
| `Func_Status` | `uint8` | - | `0-3` | Aktueller Funktionsstatus gemäß Statuskodierung. (siehe [Statuskodierung](#referenz-statuskodierung-func_status)) |
| `WP_Active` | `uint8` | - | `0-63` | Index des aktuell aktiven Wegpunkts |
| `DTG` | `uint16` | `0,1 NM` | `0-100 NM` | Distanz zum aktiven Wegpunkt (Distance To Go) |
| `DTK` | `uint16` | `1°` | `0-359°` | Soll-Kurs des aktiven Abschnitts (Desired Track) |
| `XTK` | `int16` | `0,1 NM` | `-50` bis `+50 NM` | Querablage zum aktiven Abschnitt (Cross Track Error) |

### GUI-002 Anzeige von Func_Status

Das angezeigte Datum `Func_Status` gibt in jedem Betriebszustand den aktuellen Systemzustand (`0` bis `3`) gemäß der Statuskodierung wieder. Es gibt keine Sonderfälle.

### GUI-003 Anzeige von WP_Active

Im aktiven Führungsbetrieb (`Func_Status = 2` oder `Func_Status = 3`) zeigt das angezeigte Datum `WP_Active` den Index (`0` bis `63`) des aktiven (aktuell angeflogenen) Wegpunkts an.

### GUI-004 Anzeige und Begrenzung von DTG

Im aktiven Führungsbetrieb (`Func_Status = 2` oder `Func_Status = 3`) und bei gültiger Positionsbestimmung (`Pos_Valid = 1`) zeigt `DTG` die Distanz zwischen der aktuellen Flugzeugposition und dem aktiven Wegpunkt `WP_Active` in `0,1 NM`-Stufen an. Überschreitet die berechnete Distanz den Maximalwert, wird `DTG` auf `100,0 NM` begrenzt.

### GUI-005 Anzeige von DTK

Im aktiven Führungsbetrieb (`Func_Status = 2` oder `Func_Status = 3`) und bei gültiger Positionsbestimmung (`Pos_Valid = 1`) zeigt `DTK` den Soll-Kurs vom vorherigen Wegpunkt zum aktiven Wegpunkt `WP_Active` im Wertebereich `0°` bis `359°` in `1°`-Stufen an.

Existiert kein vorheriger Wegpunkt (z. B. beim Anflug auf den ersten Routenwegpunkt oder im Modus `DIRECT TO`), wird stattdessen der Soll-Kurs von der aktuellen Flugzeugposition zum aktiven Wegpunkt ausgegeben.

### GUI-006 Anzeige, Vorzeichen und Begrenzung von XTK

Im aktiven Routenbetrieb (`Func_Status = 2`) und bei gültiger Positionsbestimmung (`Pos_Valid = 1`) zeigt `XTK` die Querablage zum aktiven Routenabschnitt in `0,1 NM`-Stufen an. Dabei bedeuten negative Werte eine Ablage links vom Soll-Kurs, positive Werte eine Ablage rechts vom Soll-Kurs (in Flugrichtung des Abschnitts) und `0` keine Querablage. Werte außerhalb des Wertebereichs werden auf `-50,0 NM` bzw. `+50,0 NM` begrenzt.

Existiert kein aktiver Routenabschnitt (z. B. beim Anflug auf den ersten Wegpunkt ohne Vorgänger oder im Modus `DIRECT TO`), wird `XTK` auf dem Navigationsdisplay mit `-` dargestellt.

### GUI-007 Darstellung im inaktiven Zustand und im Standby

Solange der Autopilot ausgeschaltet (`Func_Status = 0`) oder im Standby (`Func_Status = 1`) ist, werden `WP_Active`, `DTG`, `DTK` und `XTK` auf dem Navigationsdisplay jeweils mit `-` dargestellt.

### GUI-008 Darstellung bei ungültiger Position

Wird die Positionsbestimmung im laufenden Betrieb ungültig (`Pos_Valid = 0`), werden `DTG`, `DTK` und `XTK` auf dem Navigationsdisplay mit `-` dargestellt, da keine gültigen Navigationsgrößen berechnet werden können.

### GUI-009 Darstellung bei ungültiger Route

Wird die Route im laufenden Betrieb ungültig (`Route_Valid = 0`), werden `WP_Active`, `DTG`, `DTK` und `XTK` auf dem Navigationsdisplay mit `-` dargestellt (sofern durch den Fehlerfall nicht bereits ein Wechsel nach `Func_Status = 0` oder `Func_Status = 1` gemäß [GUI-007](#gui-007-darstellung-im-inaktiven-zustand-und-im-standby) greift).
