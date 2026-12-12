# Navigationssystem
* `AP_Active` (boolean)
  | Value | Status                 |
  | ----- | ---------------------- |
  | 0     | INACTIVE / OFF         |
  | 1     | STANDBY  / HOLD        |
* `psi_sol`(uint16) aktueller Soll/Ziel-Wert des Kurses
* `Route_Valid`(boolean) Gültigkeit der Route
  | Value | Status                 |
  | ----- | ---------------------- |
  | 0     | INVALID         |
  | 1     | VALID           |
* `n_WP` (uint8) Anzahl Wegpunkte
* `WP_Lat[i]`(int32) Breitengrad Wegpunkt
* `WP_Lon[i]`(int32) Längengrad Wegpunkt
* `WP_Type[i]`(boolean) Wegpunkt-Typ: Fly-By/-Over
  | Value | Status                 |
  | ----- | ---------------------- |
  | 0     | FLY-BY                 |
  | 1     | FLY-OVER               |
* `Pos_Valid`(boolean) Gültigkeit der Position
  | Value | Status                 |
  | ----- | ---------------------- |
  | 0     | INVALID         |
  | 1     | VALID           |
* `Pos_Lat`(int32) Breitengrad Flugzeug
* `Pos_Lon`(int32) Längengrad Flugzeug
* `v_GS`(uint16) Grundgeschwindigkeit
* `TRK`(uint16) Track - Kurs über Grund


## Schnittstelle Kurshalte-Automat

| Datum     | Typ     | Beschreibung                           | Wertebereich | Genauigkeit |
| --------- | ------- | -------------------------------------- | ------------ | ----------- |
| `psi_soll`  | uint16  | Aktueller Zielwert des Kurses          | 0 - 359 in ° | 1°          |
| `AP_Active` | boolean | Operationsstatus des Kurshalteautomats | 0; 1         | 1           |

### NAV-001 
Soll-Kurs `psi_soll` vom `Funktions-Steuergerät` wird in Grad (0-359°) in 1° Stufen gespeichert.

### NAV-002
Gibt den Zustand `AP_ACTIVE` des `Kurshalte-Automats` als entweder aktiv (*STANDBY / HOLD*) oder nicht aktiv (*INACTIVE / OFF*) aus. 

### NAV-004
Höhe und Geschwindigkeit werden nicht betrachtet/einbezogen.

### NAV-005
Der Kurshalte-Automat hält die Kursführung bei bereits korrekter Ausrichtung.

### NAV-006
Der Kurshalte_Automat ändert die laterale Ausrichtung in 1° Stufen in Richtung des `psi_soll`-Wertes, bis er erreicht ist.

### NAV-007
Wird der Trenntaster *DT_AP_Disc* betätigt erfolgt keine laterale Ausrichtungsänderung. Der Operationsstatus `AP_ACTIVE`, falls nicht 0 - INACTIVE, ändert sich von 1 - STANDBY / HOLD zu 0 - INACTIVE.

## Funktions-Steuergerät

| Datum       | Typ     | Beschreibung                           | Wertebereich | Genauigkeit |
| ----------- | ------- | -------------------------------------- | ------------ | ----------- |
| `Route_Valid` | boolean | Gibt an ob die Route gültig/nicht gültig ist | 0; 1 | 1 |
| `n_WP`        | uint8   | Enthält die Anzahl der Wegpunkte | 0 bis 64 | 1 |
| `WP_Lat[i]`   | int32   | Breitengrad des Wegpunktes mit Index i | -90° bis +90° | $10^{-7}$ |
| `WP_Lon[i]`   | int32   | Längengrad des Wegpunktes mit Index i | -180° bis +180° | $10^{-7}$ |
| `WP_Type[i]`  | boolean | Typ des Wegpunktes: Fly-By/-Over | 0; 1 | 1 |
| `Pos_Valid`   | boolean | Gibt die Gültigkeit der aktuellen Position | 0; 1 | 1 |
| `Pos_Lat`     | int32   | Breitengrad des Flugzeuges | -90° bis +90° | $10^{-7}$ |
| `Pos_Lon`     | int32   | Längengrad des Flugzeuges mit Index i | -180° bis +180° | $10^{-7}$ |
| `v_GS`        | uint16  | Grundgeschwindigkeit des Flugzeuges | 0 bis 1023 Knoten | 0,1 kt |
| `TRK`         | uint16  | Track – Kurs über Grund des Flugzeuges | 0 bis 359° | 1° |
### NAV-100 Routenführung
Bei der Routenführung werden die gespeicherten Wegpunkte je nach verhalten Fly-over, Fly-by abgeflogen (Verhalten NAV-102, NAV-103, NAV-104).
Begonnen wird bei Wegpunkt definiert in NAV-105.
Beendet wird, wenn WP_Select erreicht ist (Verhalten NAV-106, NAV-107)

### NAV-101 Direct To
Bei Direct To wird der Wegpunkt WP_Select direkt auf kürzestem Weg angeflogen (Verhalten NAV-106, NAV-107).

### NAV-102 Fly-By Wegpunkt erreicht
Fly-By, der Wegpunkt ist erreicht, wenn das Flugzeug in einem Radius von 100m vom aktuellen Wegpunkt entfernt ist.
Wenn der Wegpunkt erreicht ist und wir im Modus Nav sind, wird der Kurs zum nächsten Wegpunkt geändert.

### NAV-103 Fly-Over Wegpunkt erreicht
Fly-Over, der Wegpunkt ist erreicht, wenn unsere Position `Pos_Valid` gültig ist, `Pos_Lat` und `Pos_Lon` mit den Positions-Daten des aktuellen Wegpunktes `WP_Lat[i]` und `WP_Lon[i]` übereinstimmen (i – aktueller Wegpunkt der Liste).
Wenn der Wegpunkt erreicht ist und wir im Modus Nav sind, wird der Kurs zum nächsten Wegpunkt geändert.

### NAV-104 Wegpunkt nicht erreicht
Ist der aktuelle Wegpunkt nicht erreicht, sind Fly-By oder Fly-Over nicht vollständig durchgeführt.
TODO? Verhalten

### NAV-105 Start von Nav
Bei Start der Navigation fliegt das Flugzeug zum Punkt mit dem höchsten Index, bei dem es weniger oder genauso weit entfernt ist wie der Abstand von diesem Punkt zum vorherigen Punkt.
Befindet es sich in keinem dieser Radien fliegt es zum nächstgelegenen Punkt.

### NAV-106 Erreichen letzter Wegpunkt Fly-By
Ist der letzte Wegpunkt als Fly-By markiert, fliegt das Flugzeug parallel zur lateralen Ausrichtung des Wegpunktes in 100m Entfernung an ihm vorbei und hält diese Ausrichtung bei.
Ist die Ausrichtung des vorherigen Wegpunktes zum letzten < 0° wird rechts (> 0° links) vom letzten Wegpunkt geflogen. TODO: Was, wenn 0°?
Falls der vorletzte Wegpunkt ein Fly-By-Wegpunkt ist, gehen wir von der Ausrichtung unserer Position auf Höhe dieses Wegpunktes aus.
TODO: Oder einfach drüber fliegen (Was, wenn alle Wegpunkte in einer Reihe?)

### NAV-107 Erreichen letzter Wegpunkt Fly-Over
Wurde der letzte Wegpunkt erreicht wird die laterale Ausrichtung des Flugzeugs beibehalten.

### NAV-108 Routenspeicherung
Das Funktions-Steuergerät muss eine Route mit maximal 64 Wegpunkten speichern können. Eine Änderung der Wegpunkte zur Laufzeit tritt nicht auf.

### NAV-109 Positionsbestimmung
Das Funktions-Steuergerät bestimmt seine Position mittels GPS
